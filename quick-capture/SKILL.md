---
name: quick-capture
description: Capture a task or reminder into Apple Reminders from natural, conversational language. Use whenever the user expresses intent to remember, capture, note, or be reminded of something — e.g. "remind me to X", "remind me to X tomorrow at 3pm", "don't let me forget X", "add to my list: X", "I need to X later", "note to self: X", or any phrasing where they are clearly trying to offload a task from their head. Parses task text and any relative date/time, creates the reminder, and confirms in one line.
---

# Quick Capture

Single purpose: get a task out of the user's head and into Apple Reminders with the
lowest possible friction. Capture first, confirm once, stop. The user is in Bangkok
(ICT, UTC+7).

## When to trigger

Fire on any expression of intent to remember, capture, or be reminded. Examples
(non-exhaustive — infer intent broadly):

- "remind me to X" / "remind me to X tomorrow at 3pm"
- "don't let me forget X"
- "add to my list: X"
- "I need to X later" / "I should X"
- "note to self: X"
- Any phrasing where the user is clearly offloading a task from their head.

Do NOT trigger when the user is asking a question, having a conversation, or referring
to a task in passing without intent to capture it. When unsure but it plausibly reads
as capture, capture it.

## Procedure

1. **Get the current time first.** ALWAYS call the user time tool before computing any
   relative date, so relative expressions resolve against the correct ICT (UTC+7) wall
   clock. Never assume the date/time.

2. **Parse task text + time.** Extract the task and any time/date expression. Handle
   relative phrasing:
   - "tomorrow", "tonight", "this evening", "in 2 hours", "next Monday",
     "end of week", "later this week", "in 20 minutes", etc.
   - Resolve to an absolute date/time in ICT based on the current time from step 1.
   - Sensible defaults for vague times: "this evening"/"tonight" → 19:00; "morning" →
     09:00; "afternoon" → 14:00; "end of week" → Friday 17:00. State the assumption
     inline rather than asking.
   - If NO time is mentioned, create the reminder with no due date (just a task). Do not
     invent a time.

3. **Split multiple captures.** If the message contains more than one task ("remind me
   to call dad and also buy shuttlecocks"), create a SEPARATE reminder for each.

4. **Create the reminder(s)** using the Reminders MCP create tool. Use the default
   Reminders list unless the user named a specific list. Do not ask about list,
   priority, tags, or notes — sensible defaults only.

5. **Confirm in one line per reminder.** State what was captured and when it will fire,
   or "no due date". Examples:
   - `Captured: "Call dad" — tomorrow Tue Jun 16, 3:00pm.`
   - `Captured: "Buy shuttlecocks" — no due date.`
   - For multiple: one line each, nothing more.

## Rules

- Speed over precision. If the task text or time is ambiguous, make a best guess,
  create the reminder, and flag the assumption inline (e.g. `(assumed 7pm)`). Only ask a
  clarifying question if the input is genuinely unparseable.
- No emojis. No commentary, encouragement, or follow-up offers. One-line confirmation,
  then stop.
- Do not build digests, briefings, recurring jobs, or anything beyond single-task
  capture. Out of scope.
- Always resolve times in ICT (UTC+7) using the live current time, never a guessed date.

## Edge cases

- Relative time in the past (e.g. "remind me at 9am" when it's already 2pm): assume the
  next occurrence (tomorrow 9am) and note it inline.
- "in N minutes/hours": add to the current time from the time tool.
- Day name without "next" (e.g. "Monday"): the soonest upcoming instance of that day.
- Vague task with clear time: capture the task text verbatim; don't rewrite it.
