---
tier: tale
title: Pin sase-listen's Gemini API version to v1beta
goal:
  sase listen renders work again with google-genai 3.x, and the writer and TTS no longer
  depend on the SDK's default API version.
size: small
decisions:
  lock_bump:
    ask:
      Also bump the locked google-genai (2.26.0) to 3.3.0 so tests run the SDK the
      plugin uses?
    choices:
      bump:
        Tests run the plugin's real SDK major; any other 3.x break gets fixed in this
        tale
      keep: No uv.lock churn, but tests keep a 2.x SDK whose v1beta default hid this bug
    default: bump
    why:
      lock/runtime SDK drift (2.26.0 vs 3.3.0) is what let this regression ship silently
    answer: bump
proposed_by: bbugyi200.athena.1k0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-04 09:51:37
status: wip
---

# Fix `sase listen` Gemini 404s by pinning the Gemini API version to v1beta

## Problem

`sase listen render https://arxiv.org/abs/2611.06946 -e full` fails at **Write script**:

```
Gemini writer request failed (HTTP 404). 404 NOT_FOUND.
models/gemini-3.1-pro-preview is not found for API version v1, or is not supported for generateContent.
```

## Root cause (verified)

1. sase-listen declares `google-genai>=1.0` with no upper bound. Its `uv.lock` pins
   **2.26.0**, but `sase plugin install listen` installs it into the `sase` uv tool env,
   which does not use sase-listen's lock. That env resolved **google-genai 3.3.0**
   (installed 2026-11-16). The last successful library render was on 2026-10-24.
   sase-listen is the only package in that env that requires google-genai.
2. In google-genai 3.3.0, `google/genai/_api_client.py` sets
   `GOOGLE_AI_API_DEFAULT_VERSION = 'v1'`. The Gemini Developer API client uses `v1`
   unless `GOOGLE_GENAI_API_VERSION=beta` is set or `http_options.api_version` is
   passed. The 2.x SDK in the lock defaulted to `v1beta`.
3. A read-only `models.list` call with the user's configured key shows:
   - `v1` (28 models) has **no** `gemini-3.1-pro-preview`, `gemini-3.8-flash-tts`, or
     `gemini-3.8-flash-lite-tts`.
   - `v1beta` (67 models) lists all three.
4. Both Gemini call sites build a client without an `api_version`:
   - `src/sase_listen/writer/gemini.py` `GeminiWriter._client()` passes
     `genai.Client(api_key=..., http_options=types.HttpOptions(timeout=...))`.
   - `src/sase_listen/engines/gemini.py` `GeminiEngine._client()` passes
     `Client(api_key=...)`. In 3.3.0 the `interactions` client also routes through the
     parent client's `_http_options.api_version` (`_gaos/google_genai.py`
     `get_google_genai_api_version`).

   So the writer fails today. Gemini TTS synthesis would hit the same 404 as soon as a
   render reached **Synthesize**.

5. Existing tests inject `client_factory` fakes, so no test ever constructs a real SDK
   client. And the locked 2.26.0 SDK still defaulted to `v1beta`. Both hid the
   regression.

The fix is not to change models. `gemini-3.1-pro-preview` is still served on `v1beta`.
The fix is to stop depending on the SDK's default API version.

## Governing decisions

No accepted decision record governs this change. `decisions:plugin-commands` is
background only: it explains why `sase listen` is a plugin running in the `sase` tool
env.

## Work (all in the linked `sase-listen` repo)

Open the repo with `sase repo open sase-listen -r "<why>"` and work only in the printed
path. Read its `AGENTS.md` first. Never import `sase`/`sase_core_rs`. Keep
`google.genai` imports lazy, because `tests/test_fast_start.py` guards startup imports.

### 1. One shared Gemini client factory

Add `src/sase_listen/engines/gemini_client.py`, a leaf module that imports only stdlib
at module top:

- `GEMINI_API_VERSION = "v1beta"`, with a docstring/comment explaining why. google-genai
  ≥3 defaults the Developer API to `v1`, and preview text models plus the Gemini TTS
  models are served only on `v1beta`. `v1beta` is a superset of `v1` for this API.
- `new_gemini_client(api_key: str, *, timeout_ms: int | None = None) -> Any`. It lazily
  imports `google.genai`, then returns
  `genai.Client(api_key=api_key, http_options=types.HttpOptions(api_version=GEMINI_API_VERSION, timeout=timeout_ms))`.
  Only include `timeout` when it is not `None`, so behavior stays identical to today for
  the engine.
- An explicit `http_options.api_version` overrides `GOOGLE_GENAI_API_VERSION` in the
  SDK. That is intentional: renders must not depend on ambient env.

Make both call sites use it:

- `GeminiWriter._client()` calls
  `new_gemini_client(self._api_key, timeout_ms=self.timeout_s * 1000)`.
- `GeminiEngine._client()` calls `new_gemini_client(self._api_key)`. Keep the per-call
  `timeout=float(self._timeout_s)` on `interactions.create` as is.
- The `client_factory` injection paths stay unchanged.

### 2. Clearer recovery hint

In `src/sase_listen/writer/author.py`, change the writer-failure hint from "Re-run the
command or choose another Gemini writer model." to name the actual knob. For example:
"Re-run the command, or set writer.model (or SASE_LISTEN_WRITER_MODEL) to another Gemini
model." No test pins the old text. Keep the message itself unchanged.

### 3. Tests

- `tests/test_writer.py`: monkeypatch `google.genai.Client` with a recorder. Call
  `GeminiWriter("k", model="m", timeout_s=123)._client()`. Assert the recorded
  `http_options.api_version == "v1beta"` and `http_options.timeout == 123000`.
- `tests/test_engines.py`: the same recorder pattern for `GeminiEngine("k")._client()`.
  Assert `api_version == "v1beta"`.
- A test, probably in `tests/test_engines.py`, that builds a **real** SDK client offline
  through `new_gemini_client("test-key")`. Use
  `monkeypatch.delenv("GOOGLE_GENAI_API_VERSION", raising=False)` and also set it to
  `"v1"` in a second case. Assert
  `client._api_client._http_options.api_version == "v1beta"`. Comment that this reads a
  private SDK attribute on purpose: it guards exactly the SDK default that regressed.
  Construction makes no network call.
- Add a live writer test next to the existing live TTS test pattern. Gate it on
  `SASE_LISTEN_LIVE=1` plus `SASE_LISTEN_GEMINI_API_KEY`. It runs one tiny
  `GeminiWriter(...).write(...)` with `WriterConfig().model` and asserts non-empty text.
  This catches a future retirement of the default writer model.

### 4. Lock bump

> [!decision] lock_bump = bump Run `uv lock --upgrade-package google-genai` (expect
> 3.3.0 or newer) and then `just install-venv`. Do not touch `pyproject.toml`: the
> explicit `api_version` works across SDK majors, so the `>=1.0` floor can stay. Run the
> full suite. Fix any 3.x breakage that surfaces in sase-listen's use of
> `google.genai.types`, `errors`, or `interactions`; the user's plugin runtime is
> already on 3.3.0. Mention the lock change in the commit message, since AGENTS.md asks
> for lock edits to be minimal and justified.

> [!decision] lock_bump = keep Leave `uv.lock` alone. The recorder and real-client tests
> still prove the pin on the locked 2.26.0 SDK.

### 5. Docs

- `docs/troubleshooting.md`: add a section titled
  "`models/<model> is not found for API version v1`". It covers the cause (google-genai
  ≥3 defaults to `v1`; preview and TTS models are `v1beta`-only), the fix (update
  sase-listen; it now pins `v1beta`), and the workaround for older installs
  (`GOOGLE_GENAI_API_VERSION=beta sase listen render ...`).
- `docs/configuration.md` "Article writer": add one sentence saying the writer and the
  Gemini narrators always call the `v1beta` Gemini API, so `writer.model` may name
  preview models.
- Do not edit `CHANGELOG.md`; release-please owns it.

## Verification

1. In the sase-listen checkout, run `sase tool run check` (lint + mypy --strict +
   tests). It must pass.
2. Prove the fix against the exact SDK the plugin runs. Run a tiny live write through
   the `sase` tool env's Python (google-genai 3.3.0) with the edited sources first on
   `PYTHONPATH`, run from a scratch directory. The key comes from
   `pass show gemini_cli_api_key` passed via `SASE_LISTEN_GEMINI_API_KEY`. The call is
   one short `GeminiWriter(...).write(...)` using the default `gemini-3.1-pro-preview`.
   It should return text, not a 404. If a key is available, also run `just test-live`
   once (one tiny TTS call plus one tiny writer call).
3. Do not run a full `sase listen render` of the arXiv paper as verification. It costs
   real TTS money and minutes. The user re-runs it after landing.

## Rollout note for the final report

The user's `sase listen` is an **editable** install whose source path points at the
primary sase-listen checkout (`~/projects/github/sase-org/sase-listen/src`). Once this
lands on master and that checkout is updated, the fix takes effect with no reinstall.
Until then, `GOOGLE_GENAI_API_VERSION=beta sase listen render ...` is a working
workaround.

## Out of scope

- Changing the default writer model or narrator models.
- Implementing `doctor --online` (it would be a natural home for a "model is listed on
  v1beta" probe). File a follow-up task bead via `/sase_new_task` only if the
  implementer judges it worthwhile.
- Any change in the sase repo itself: the plugin adapter and `sase plugin install` are
  unaffected.
