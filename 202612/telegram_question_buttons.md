---
tier: tale
title: Keep the buttons on open Telegram questions
goal:
  Polling leaves an open Telegram question's buttons and pending reply intact so Bryan
  can answer from the phone, including after tapping Custom.
size: small
decisions:
  after_custom:
    ask: What should happen to a question's 📋 copy buttons when you tap 💬 Custom?
    choices:
      keep: They stay, so you can copy the text you were asked to send while you reply
      remove: They disappear with the other buttons, as they do today
    default: keep
    why: Custom is where you paste, so that is when a copy button is needed most
    answer: keep
proposed_by: bbugyi200.athena.sase-25z--review
proposed_with: codex/gpt-6.3-astra
bead: sase-25z
decided_by: reviewer
decided_via: tui
create_time: 2026-12-27 15:20:17
status: wip
---

- **BEAD:** sase-25z

# Keep the buttons on open Telegram questions

## Answer to the task

Yes. **The next cleanup removes the buttons from open questions in the current format**,
usually within 30 seconds.

The screenshot shows an agent-completion message, which correctly has only Fork. It
arrived at 14:19:05, just before the 14:19:23 capture, and pushed the question out of
view. The question came from the Apollo bot at 14:16:59: "Phone check 1 … Please send
this in the SASE group from your phone". It was sent with three answer buttons, 💬
Custom, and `📋 Untagged test message`.

## Cause

After each poll, `_question_handled()` in `src/sase_telegram/inbound.py` checks only
`question_request.json` and `question_response.json`. SASE now writes `request.json` and
`response.json`. The receiver mistakes the missing old request for a closed question. It
removes the keyboard, deletes the pending record and stops waiting for typed replies,
even if Bryan already tapped 💬 Custom.

Evidence:

- Apollo's next question, `b822ea00`, was sent at 14:58:07. Its Telegram record was gone
  by 14:58:09, although nobody had answered it.
- The table compares today's check with the one proposed below, on every question stored
  on athena and apollo.

  | Questions | Count | Today: "handled" | Proposed: "handled" |
  | --------- | ----- | ---------------- | ------------------- |
  | Answered  | 217   | 217              | 217                 |
  | Cancelled | 18    | 18               | 18                  |
  | Open      | 6     | **6**            | **0**               |

- Only 1 of the 217 answers was given in Telegram.
- The check dates from July. Its only question test writes the old filenames, so it
  passes.

Other gates use a different file check. Leave the separate shared-store check for
handled or expired actions in place.

## Changes

All code is in the linked `sase-telegram` repo. Open it with `/sase_repo`.

1. **`src/sase_telegram/question_flow.py`**: this module already knows both filename
   pairs, so the rule belongs here.
   - Add `request_path(response_dir)`. Prefer `request.json` when it is a file, else use
     `question_request.json`. Use that choice in both `load_question_request()` and
     `response_path()` so the filenames always match.
   - Add `is_settled(response_dir)`: true when `response_path(response_dir)` exists, or
     `cancellation.json` exists, or `request_path(response_dir)` does not exist.
2. **`src/sase_telegram/inbound.py`**: `_question_handled()` keeps its guard for a
   missing `response_dir` and otherwise returns `question_flow.is_settled(...)`. Old
   question folders keep working.
3. **`src/sase_telegram/scripts/sase_tg_inbound.py`**: `_run_post_poll_cleanup()` logs
   one INFO line per dismissal attempt with the card's prefix and which check triggered
   it (bundle files or shared store). Telegram edits can fail and retry.
4. **Copy buttons after 💬 Custom**

   > [!decision] after_custom = keep In `inbound_handlers/questions.py`, change the
   > `await_custom` keyboard only when `_await_typed_answer()` succeeds. If the reply
   > box fails, keep all buttons. Otherwise keep only the current question's copy
   > buttons. A public helper in `formatting.py` can reuse `_display_question_copy()`
   > and `_copy_button_rows()`, returning `None` if no rows qualify. Answering already
   > clears the keyboard. Other gates keep their current behavior.

   > [!decision] after_custom = remove Leave the `await_custom` branch as it is.

5. **Docs**
   - `docs/outbound.md`: the User Question row also lists copy buttons for declared
     values up to 256 characters.
   - `docs/inbound.md`, "Two-Step Actions", step 3: with `after_custom = keep`, say that
     a question keeps its copy buttons.

## Tests

- Create real questions with `create_gate()` and `user_question_gate_spec()`. Use a fake
  Telegram client. Point SASE and the plugin at the same temporary store and leave both
  cleanup checks and the callback guard active.
  1. Render a question with options and a short copy value. Check the options, 💬 Custom
     and 📋. Record it as outbound does under `notification.id[:8]`. Run
     `_run_post_poll_cleanup()`. Expect no edit and a live pending record.
  2. Tap a rendered option using freshly loaded pending actions. Check the saved answer
     and source `telegram`.
  3. Answer another question outside Telegram. Run cleanup twice and check that the
     keyboard and Telegram record are removed only once.
  4. In the group, tap 💬 Custom, run cleanup, then reply to the box. Check that the
     full text reaches `custom_feedback` and both reply entries clear. With
     `after_custom = keep`, check the markup. Only 📋 remains until the answer clears
     it. No eligible copies means no keyboard. If the box fails to open, all buttons
     stay.
- `is_settled()`: open, answered, cancelled and missing request, for both filename
  pairs. Keep the existing old-filename test.

Confirm that the regression test fails without the fix. Then run `sase tool run check`
in `sase-telegram` (`decisions:guarded-recipes`).

## Verification and rollout

- **Bryan runs `sase update` on athena and apollo.** Agents do not reinstall the live
  tools (`decisions:global-install-is-human-only`). The receiver reloads itself when its
  code changes.
- Tell `sase-25a.1.7` in a bead note to repeat phone check 2 after both updates. The
  buttons on `b822ea00` are already gone. Bryan can answer "It did not work" in the TUI,
  but only a Telegram reply to a fresh question tests 💬 Custom.
- After verification, the implementer records a return on `sase-25z` before closing it.
  Cite the commit in the note and return if available. If the host has yet to create it,
  cite the approved plan and report the check result
  (`decisions:host-owned-completion`).

**How Bryan checks it:** after the update, wait a minute after the next question arrives
in Telegram. Its buttons are still there, and tapping one answers it.

## Not included

- Buttons are not restored on questions that already lost them.
- The completion message in the screenshot does not change.
