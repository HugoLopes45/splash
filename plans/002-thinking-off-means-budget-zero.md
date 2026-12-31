# 002: A request that turns thinking off gets a thinking budget of 0 where the template cannot turn it off

**Commit:** f34f610b
**Status:** REJECTED, nothing applied. The fix made 10 existing assertions fail (`dev/tests/server/test_chat_formats.py`, `test_a_request_s_constraint_goes_on_from_what_its_prompt_wrote` and `test_a_turn_is_constrained_to_what_its_request_allows`), which pin on purpose that `reasoning_effort: none` still admits reasoning on Muse Glimmer. `server/dialects/anthropic.py:151-152` also maps a Messages request without a `thinking` field to `none`, so the rule would remove reasoning from those agents. Clients that want no reasoning send `thinking_token_budget: 0`.

## Why this matters

Muse Glimmer 1.5's chat template has no "off": `reasoning_effort: "none"` and `enable_thinking: false` are rendered at `low`. No thinking cap is sent, so the reasoning is spent out of `max_tokens`, and a short request can end with empty content and `finish_reason: "length"` (reported upstream as incoai/splash#1612). The server already has the lever: a thinking budget of 0 holds the turn with a grammar that admits no reasoning message. This plan connects "the request said off" to that lever.

This deliberately changes a behaviour documented in `docs/server.md`. The owner approved diverging from upstream here.

## Context

**Files in scope:**
- `server/frontend.py`
- `dev/tests/server/test_chat_formats.py`
- `docs/server.md`

**Files explicitly out of scope:** `server/chat_templates.py` (the prompt keeps rendering `low`; do not change the alias logic), `server/backend.py`, `server/chat_format.py`, everything under `runtime/`, `install/`, `app/`.

**Exemplar to follow:** `dev/tests/server/test_chat_formats.py`, class containing `test_a_grammar_holds_a_turn_whose_budget_is_0` (line 2408) and `test_a_budget_caps_its_reasoning_and_none_is_refused` (line 2391): they build `muse().frontend(...)`, call `prepared(frontend, **fields)` and assert on `job.thinking_token_budget` and `job.constraint`.

**Conventions (CONTRIBUTING.md):** one rule for every case, no model-name special cases; tests assert behaviour; comments give the rule and its reason and cite nothing outside the repository.

## Current state

`server/frontend.py:1048` and `1061-1073` (in the method that builds the generation job of a Chat body)

```python
        options = self._generation_options(body, stop_field)
```

```python
        prompt = self._prepare_prompt(
            body, responses_tools, deadline=deadline, without_slot=without_slot
        )
        tools, tool_policy = prompt.tools, prompt.tool_policy
        response_schema, response_validator = (
            prompt.response_schema,
            prompt.response_validator,
        )
        # Of a spent budget the engine forbids one token of what opens the reasoning. A model that opens it with a
        # header then writes a broken one where its turn would begin so: a grammar holds a turn whose budget is 0.
        reasoning = not (
            options.thinking_token_budget == 0 and self.chat_format.think_header_ids
        )
```

`server/frontend.py:1288-1298`

```python
    def _thinking_token_budget(self, body):
        """The request's thinking budget, else the server's; None (sent as -1) for no cap."""
        budget = body.get("thinking_token_budget")
        if budget is None:
            return self.default_thinking_token_budget
        ...
        return None if budget == -1 else budget
```

`server/frontend.py:177-188`: `GenerationOptions` is a frozen dataclass with a `thinking_token_budget: int | None` field.

`server/frontend.py:99-105`: the prepared prompt carries `reasoning_effort: str | None` and `enable_thinking: bool | None`.

`server/frontend.py:772-776`: a server-wide `--reasoning-effort` replaces the request's effort and sets `enable_thinking` to `None`.

`server/frontend.py:329-339`: the `reasoning` property returns a dict whose `"off"` key is true when the template can turn reasoning off.

`server/chat_format.py:255`: `least_budget: int = 0`; line 519 sets `least_budget=1` for the Mistral 5 format, which cannot take a budget of 0.

`docs/server.md:817` and `822-826`

```
| Muse Glimmer 1.5 | `low`, `medium`, `high`, `xhigh` | `xhigh` | Reasons at `low` |
```

```
Muse Glimmer's and Mistral 5's publishers give no way to turn the reasoning off,
so `none` and `enable_thinking: false` are served as `low`. A model that still
reasons at `none` needs room for it in the output limit, or a
[thinking budget](#thinking-token-budget), which can be 0; Mistral 5 then still opens
its reasoning for one token, as it does not answer without.
```

## The rule to implement

After the prompt is prepared, the job's thinking budget becomes `self.chat_format.least_budget` when ALL of these hold:

1. The request turned thinking off: `prompt.enable_thinking is False or prompt.reasoning_effort == "none"`.
2. The template has no off of its own: `not self.reasoning["off"]` is not usable as is if `self.reasoning` returns the `NO_REASONING` dict for formats where effort decides nothing (its `"off"` is `False` too). Read `server/frontend.py:329-339` and `server/chat_templates.py:237` and `:680-694`, and pick the condition that is true exactly when the template rendered an alias for `none` (for example: the effort actually rendered differs from `none`, or `"none"` is in `self.effort_aliases` after rendering). Prefer a fact the frontend already computes over a new one.
3. The request body itself sets no `thinking_token_budget` (the key is absent or `null`). An explicit request budget, including `-1`, always wins. A server default (`--thinking-token-budget`) does not win: an explicit off is the stronger statement and the least budget is never above a cap.
4. The format opens its reasoning with a header (`self.chat_format.think_header_ids` is truthy), which is the case in which a budget of 0 is enforceable by the existing grammar.

Use `dataclasses.replace(options, thinking_token_budget=...)`. Place it between the end of `prompt = self._prepare_prompt(...)` and the `reasoning = not (...)` line, so the existing budget-0 handling at lines 1071-1085 applies unchanged.

For Muse Glimmer `least_budget` is 0, so the turn is grammar-held. For a format with `least_budget` 1 and `think_header_ids` falsy the rule does nothing, which is the current behaviour.

## Steps

1. Baseline. From the repository root run:
   `/Users/hugo/Desktop/Dossiers/Projets/Perso/splash/.venv/bin/python dev/tools/python_tests.py --jobs 4 --start dev/tests --pattern 'test_chat_formats.py'`
   - Verify: it reports ok. Record the summary line. If it fails before any edit, STOP.
   - This interpreter belongs to another checkout of the same commit and is used read-only; do not create a virtualenv and do not install anything.

2. Implement the rule in `server/frontend.py` with a comment stating the rule and its reason in the file's style (no issue numbers).

3. Requests that combine this implicit budget of 0 with `ignore_eos` would now hit the existing 400 at lines 1076-1084. Keep that refusal; its message already names the budget of 0.

4. Tests in `dev/tests/server/test_chat_formats.py`, next to `test_a_grammar_holds_a_turn_whose_budget_is_0`:
   - New test: for each of `{"reasoning_effort": "none"}`, `{"enable_thinking": False}`, `{"chat_template_kwargs": {"enable_thinking": False}}` on `muse().frontend(constraint_factory=muse().factory)` (follow the exemplar's construction exactly), `prepared(...)` gives `job.thinking_token_budget == 0` and a non-None `job.constraint`, and the rendered prompt still contains `Reasoning strength: 8.`.
   - Same three forms with a server default: `frontend(default_thinking_token_budget=5, ...)` still gives 0.
   - An explicit request budget wins: `{"reasoning_effort": "none", "thinking_token_budget": 3}` gives 3, and `{"reasoning_effort": "none", "thinking_token_budget": -1}` gives `None`.
   - A request that does not turn thinking off is unchanged: `{}` and `{"reasoning_effort": "low"}` give `None` on a frontend without a default budget.
   - A model whose template has its own off is unchanged: `prepared(inkling2().frontend(), reasoning_effort="none")` has `constraint is None` and the same budget as before the change (read it at baseline).
   - Server-wide effort: `muse().frontend(reasoning_effort="none", ...)` with an empty request gives 0, if the frontend constructor accepts `reasoning_effort` (it is read as `self.reasoning_effort`). If the fixture cannot build that, report it instead of inventing a path.

5. Existing tests that now fail are evidence, not obstacles. `test_the_request_s_effort_is_told_to_the_model` (line 2284) and `test_the_log_says_once_what_none_is_served_as` (line 2273) call `prepared(frontend, reasoning_effort="none")` on a frontend built without a constraint factory. If they fail only because a grammar is now needed, give those fixtures the factory the exemplar uses; keep every existing assertion. If any existing assertion about prompts, aliases or logs would have to change, STOP and report.

6. Also run the suites of the other dialects, since Messages and Responses requests reach the same job builder:
   `/Users/hugo/Desktop/Dossiers/Projets/Perso/splash/.venv/bin/python dev/tools/python_tests.py --jobs 4 --start dev/tests/server --pattern 'test_*.py'`
   - Report every test whose result changed against a baseline run of the same command made before step 2. A Messages request without a `thinking` field is served at effort `none`; say explicitly whether it now gets a budget of 0, with the test or code line that shows it. Do not change dialect code.

7. `docs/server.md`: change the Muse Glimmer cell at line 817 from `Reasons at \`low\`` to `No reasoning (a thinking budget of 0)`, and rewrite lines 822-826 to say: both publishers give no way to turn the reasoning off, so the prompt is rendered at `low`; for a model that opens its reasoning with a header (Muse Glimmer) a request that turns thinking off and sets no budget of its own is given a thinking budget of 0, so it answers without reasoning; Mistral 5 still reasons at `low` and needs room in the output limit or a budget. Keep the link to `#thinking-token-budget`.

## Done criteria

- [ ] The command of step 1 reports ok after the change; summary line reported.
- [ ] The command of step 6 shows no result changed against its baseline, other than the new tests; or each change is listed with its cause.
- [ ] `git status --short` lists only the three files in scope.
- [ ] Repository gate `make check` (CONTRIBUTING.md): NOT to be run by the executor. Report it as not run. The reviewer owns this gate.

## Test plan

Step 4. Pattern file: `dev/tests/server/test_chat_formats.py`, the two tests named under Exemplar.

## Maintenance note

Coding agents that speak the Messages API without a `thinking` field are served at `none`; with this change they may stop reasoning on Muse Glimmer and run under a grammar. That is the intended reading of "off", and a client that wants reasoning asks for it, but it is the first thing to check if tool-call quality changes. If upstream settles #1612 differently, prefer upstream's rule at the next port.

## Escape hatches

- If the baseline fails, STOP.
- If rule condition 2 cannot be expressed from facts the frontend already has, STOP and report the candidates.
- If an existing assertion about rendered prompts, aliases or log lines must change, STOP and report it.
- Do not commit, push, start a server, download a model, or install packages. Do not touch files outside the three in scope.
