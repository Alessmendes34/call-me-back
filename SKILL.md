---
name: call-me-back
description: Calls the user back to their computer when long work finishes, by sending a phone push and then asking a simple yes/no question before one small, harmless action. Use when the user says they are stepping away (gym, TV, kitchen, bed) or asks for a reminder, ping, alert or notification when something is done, e.g. "ping me when it's finished", "let me know when you're done", "remind me to come back", "call me back", "me avisa quando terminar", even if they do not name the skill.
---

# Call me back

The user walks away while work runs. A finished message on a screen nobody is
looking at does not reach them. A push plus a question waiting for an answer does.

## When the user asks

1. Say in one line that you will push to their phone and leave a yes/no question at the end.
   Mention that phone pushes need Remote Control connected and the Mac's lid open.
2. If the work continues after this turn (a background task), hold the computer awake
   with `mcp__ccd_host__request_keep_awake` (`until: "session_idle"`), if that tool exists.
3. Keep working. No pushes for progress. Push early only if you are blocked on something
   only the user can do, and say what it is.

## When ALL the work is finished

Check the results first. Then, in this order:

1. **Push** with `PushNotification` (load it with ToolSearch if needed). One line, under
   200 characters, result first, then the question.
   Example: "33 songs saved, acapella ready. Open the folder?"
2. **Ask** with `AskUserQuestion`: one question, two options, "Yes" and "Not now".
   If a real decision is waiting, ask that one. Otherwise offer one small action that is
   useful and easy to undo:
   - open the folder or file that was just made
   - show the finished list or report
   - bring the app they need next to the front
3. **Yes:** do only that action, then give the full summary.
   **Not now, dismissed or no answer:** do nothing, then give the full summary.

If `AskUserQuestion` is missing, end the message with the question instead.

## Limits

- One push and one question per finished job. Never repeat them to get attention.
- The question must be real: do what was asked and nothing more.
- "Yes" covers only the action named in the question. Deleting, sending, buying,
  publishing or changing settings always needs its own clear question, never this one.
- Never run something risky just to trigger a permission prompt, and never approve a
  permission prompt for the user.
- If work failed or is only partly done, the push says so.
- Report a push as "requested", not "delivered": the tool cannot confirm it arrived.
