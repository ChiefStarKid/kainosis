# PRD: memory that grows in the background

Issue: [#41](https://github.com/ChiefStarKid/kainosis/issues/41) · Stage: Later · Labels: roadmap, km, data-handling

## Problem
Building a useful memory takes a habit that new users do not have yet, and past sessions already hold decisions and corrections that were never saved.

## Goal
An opt-in scheduled job reads the user's past sessions and grows memory from them, with safe changes applied automatically and doubtful ones left for the user.

## What it does
- **One scheduled task, two modes.** *Seed* works back through past sessions in small chunks, newest first. *Steady* handles only new sessions.
- **Reads session transcripts only.** Reading documents, folders or mail would be a much larger permission and is out of scope.
- **A trial first.** For two weeks or 30 proposed changes, whichever is later, nothing is applied. A kind of change is then applied automatically only if at least 90% of that kind were accepted unchanged.
- **Always held for the user:** deletions, retirements and anything that cannot be checked.
- **Writes through the save queue** (see the safe saving PRD), never beside a live close-out.
- **Reports when asked.** Each run leaves a record, shown by `km status`. It sends no messages. Any change can be undone.
- **Quality check.** After each seed chunk, a fixed set of test questions is replayed to see whether memory got better at answering them. If it got worse, seeding stops there.
- A limit on tokens per run, and a one-command pause.

## Levels of trust
Every note or link is *unconfirmed*, *system-verified* or *human-verified*.
- Doubtful items are marked "needs confirmation", not deleted or rewritten, and come up at the next manual close-out. They are still used, labelled as unconfirmed.
- A note is raised to system-verified only on strong evidence: the user says it again in their own words, or a check passes (a file exists, a link works). Frequent use alone never counts.
- Any contradiction drops it back to unconfirmed. Facts about clients or money need the user's yes.

## Getting a new user started
- One setup step. Nothing passive runs without a clear yes, and PRIVACY.md describes it first.
- Start small: "Anything to remember from today?" with two or three items, in plain words.
- Show the payoff ("used your note on X"), and ask fewer questions as trust builds.
- Setup checks that git and Python are present, the memory folder is set, and scheduled tasks are available, and says how to fix anything missing.

## Permissions
- **Reads:** the user's own session transcripts and the memory folder.
- **Writes:** the memory folder only.
- **Never:** network access, sending anything, or writing elsewhere.

These are shown in plain words and added to settings only on the user's yes.

What testing showed (Claude Code desktop app, Windows, scratch copies only):
- A scheduled run can run the plugin's scripts; safe changes were applied and a deletion was held.
- Deny rules blocked writing to a protected folder and a network request. Allow rules cannot restrict a user whose settings already allow everything, so the limits must be deny rules.
- A scheduled task takes the folder and permission mode of the session that creates it. Setup must create it from the right folder and not in bypass mode.
- Deny rules do not stop a script from writing elsewhere by itself, so the plugin's scripts must refuse paths outside the memory folder.
- The documentation indicates a plugin cannot install permission rules itself (not tested).

## Limits
The desktop app must be open for a run to happen, runs use the user's own plan, and each user sets up their own task. Not meant for highly sensitive work.

## Risk
Running unattended means the checks and the undo history replace the user's confirmation. If the checks are weak, wrong notes can build up unnoticed. The trial period is the test of that.

## Data handling
Reads session transcripts on a schedule; excerpts are sent to the model as in any session. Off unless the user opts in. Needs a PRIVACY.md change and a CHANGELOG "Data handling" entry before release.

## Dependencies
The safe saving PRD, #23, #39.

## Done when
A user can opt in, see the permissions, run the trial, and undo any change; nothing runs without opt-in; held kinds are never applied automatically; and these cases pass in CI.
