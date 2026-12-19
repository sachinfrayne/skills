---
name: report-to-reasoning
description: For a worker AI session (a cheaper model such as Haiku): write this session's status report in chat as one copyable markdown block, for the user to pass to the reasoning AI themselves, then tick off the task list and wait. Use when the user says "report to the reasoning AI", "report to opus", "give the report", "hand this back", or "what's done, what's not, what's left".
---

# Report to the reasoning AI

Two roles:
- **Reasoning AI:** the capable model (Opus, or anything above it) in another session. It plans the work and sets the
  next tasks.
- **Worker AI:** this session, a cheaper model that carries out the steps it was given.

This skill turns the worker session's work into one status report, shown here in chat inside a markdown code block
the user can copy. The user passes it to the reasoning AI themselves. Nothing is sent by this session.

## Steps

1. Write the report in three parts, in plain text:
   - **Done:** each finished item, with its evidence (PR number, release tag, commit, or the check that passed).
   - **Not done:** each item started or planned but not finished, with the reason. Include every step you stopped at
     because it was unclear or did not match what the prompt expected, and say exactly what you saw.
   - **Still needs doing:** each open item, marked as the user's action, someone else's action, or this session's
     action.
2. Name anything that is waiting on the user or on another person, in one line.
3. Put the whole report in one fenced code block tagged `markdown`, so it has a copy button. Put nothing else inside
   the block.
4. Ask the user to confirm which open items still need them. Do not decide that yourself.
5. If the app keeps a task list for this session, mark every step done rather than sending an empty list (an empty
   list is rejected). Tell the user the list is ticked off, not removed.
6. Stop and wait for the reasoning AI's next instructions, which the user will paste in. Do not start new work from the
   list or from this report, and do not start other agents on your own.

## Rules

- Do not send anything anywhere: no messages to other sessions, no Slack, no email, no outside service. The report
  stays in this chat. The user decides what to pass on.
- Never put secret values, tokens or `.env` contents in the report. Follow the project's rules on customer or personal
  data (for example, slugs and counts instead of names).
- Recurring or scheduled items still running here (a wakeup, a cron job) go in the report, so the reasoning AI knows
  about them.
