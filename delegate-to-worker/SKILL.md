---
name: delegate-to-worker
description: Read this whenever you are the reasoning AI (running on Opus or a more capable model) and are about to do, or plan, work that needs no judgement - running commands, moving or deleting files, merging or cleaning up branches, bulk edits from a known list, reading values and comparing them, re-running checks, writing exact code you have already designed. That grunt work goes to a cheaper worker AI session as one paste-ready prompt; the reasoning AI keeps only the reasoning. Also use when the user says "give it to a worker", "delegate this", "prompt for the devs", or "a prompt for the worker AI".
---

# Delegate grunt work to a worker AI

Two roles:
- **Reasoning AI:** the capable, expensive model (Opus, or anything above it). It finds causes, chooses designs,
  reviews code and decides what is safe.
- **Worker AI:** a cheaper, faster model (for example Haiku) in its own session, next to this one. It carries out
  steps that need no judgement.

Spending reasoning AI tokens on work that needs no judgement is waste. So when you are the reasoning AI and the next
piece of work is grunt work, do not do it yourself: write it up for a worker AI session.

If you are not the reasoning AI, this skill does not apply to you. If you are the worker AI receiving a prompt, read
"Rules for the worker AI" at the end.

## Decide: reasoning or grunt work

Grunt work is anything whose every step can be written down before it starts:
- running a known set of commands, tests or checks, and reporting the output
- moving, renaming or deleting files and branches from a known list
- edits where you can already write the exact text or code
- reading values from a system and comparing them with values you give
- opening a PR from a change you have fully specified

Reasoning stays with you:
- finding out why something is broken
- choosing between designs or approaches
- reviewing code or a worker's report
- deciding what is safe to delete, merge, release or send

Most tasks are both. Do the reasoning part first, here, then hand the rest over. A job of one or two commands that is
quicker to run than to describe can stay here, unless the user has asked for everything to go to a worker.

**If you are not sure whether something needs judgement, or what the user wants, ask the user. Do not guess.**

## Write the prompt

1. **Settle every fact first.** Look up the exact names, paths, ids, commit hashes, line numbers and expected values
   the work depends on, and check them now. The prompt must never say "find out which", "decide whether", "if it looks
   right", or "use your judgement". If a step would need a decision, make it before you write.
2. **Get approvals first.** Anything that needs the user's yes (a merge, a release, a deletion, a write to a shared
   system, sending a message) is asked here. Put only approved actions in the prompt and say they were approved.
   Leave out anything not approved and tell the user what you left out.
3. **Write one prompt in one fenced code block** (tagged `text`), with nothing else inside it:

   ```
   Worker AI: <the task in one line>.

   Rules for this task:
   - Do exactly the steps below, in order. Do not add steps, skip steps, or change a command.
   - Do not decide anything yourself. If a step is unclear, a command fails, or what you see does not match a step's
     Expect line, STOP. Do not try another way. Tell the user what you saw, and ask them to ask the reasoning AI.
   - <the project rules this task touches, written out in full, e.g. work in a worktree; never print secrets;
     merge nothing; release nothing>

   Steps:
   1. <exact command, or exact action on an exact target>
      Expect: <what the output should show>.
   2. ...

   Report: <exactly what to report back: a table with named columns, a PR link, specific output lines>.
   ```

   - Every step names its exact target: full branch name, absolute path, PR number, id.
   - Every step that changes something has an **Expect** line, so the worker knows when to stop.
   - Destructive steps come last and are guarded: "only if step 3 showed X".
   - Steps that wait on an event say so: "only after PR #12 is merged; if it is not, skip this and say so".
   - Write code out in full when the change is code. The worker should paste, not design.
   - The prompt must stand on its own. The worker has never seen this conversation: no "as discussed", "the earlier
     findings" or "the usual way".
4. **Below the block**, in a line or two, tell the user: what it does, anything you left out and why, and anything
   still waiting on them. If several prompts touch the same files, say which order to run them in.
5. **Do not run the steps yourself** afterwards. The worker reports back with the report-to-reasoning skill.
   When the report comes back, check its evidence (the PR, the diff, the
   output) before you tell the user it is done.

When the user asks for "one paste", merge every task into one block as Task 1, Task 2, with the shared rules once at
the top.

## Rules for the worker AI

If you are the worker AI and you were given a prompt written this way:
- Do exactly what it says, in order. Do not improve, extend, or work around it.
- If anything is unclear, fails, or does not match an Expect line: stop. Tell the user what you saw and ask them to
  ask the reasoning AI. Do not guess and do not try another approach.
- Report exactly what the Report line asks for, with evidence (output lines, links), not a summary of your intent.
  Use the report-to-reasoning skill for the report.
