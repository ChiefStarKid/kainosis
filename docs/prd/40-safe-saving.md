# PRD: safe saving, with close-outs landing one at a time

Issue: [#40](https://github.com/ChiefStarKid/kainosis/issues/40) · Stage: Next · Labels: roadmap, km, data-handling

## Problem
Sessions running in parallel share one memory folder. A close-out reads memory, spends minutes asking questions, then writes. By then another session may have changed the same files, so one can overwrite the other. A lock around the write alone does not fix this, because the read is already out of date.

## Goal
Every close-out is saved as a small, checked change on top of the current memory, one at a time, by a plain script. A change that cannot be saved cleanly is set aside and the others carry on. The user never has to learn git.

## Design
1. **Snapshot.** The close-out records the version of memory it read.
2. **Draft.** It writes its changes on a separate copy. Nothing is locked while the user answers questions.
3. **Submit.** After the user confirms, the change joins a first-in, first-out queue. The session does not wait.
4. **Land.** A script takes one change at a time, applies it on top of the current memory, runs the memory health checks, and saves it. No model is involved.
5. **Set aside.** Edits to different lines merge on their own. A clash on the same line, or a failed check, sets that change aside with the reason and both versions.
6. **Retries.** Only for passing causes, such as a file briefly held by another program: a few short, fixed waits.

## Requirements
- The memory folder is its own local git repository. No remote or hosting is needed, and nothing is pushed. If git is missing, saving stops; reading and the audit still work.
- Files that only ever gain lines (the log and eval records) merge without clashing.
- Direct commits to memory are rejected unless they come through the queue. This guards against accidents, not against a determined user.
- A lock left behind by a crashed run is cleared only when it is old and no git process is running, and the user is told.
- Edits the user made by hand are saved automatically as their own save point before the next landing, so nothing is lost and no one is asked. If a file was changed in the last two minutes, the landing waits until it has been quiet for that long.
- A change that is set aside is always recorded and shown by `km status`, with a desktop notification. Telling the originating session is optional and off by default.

## Git stays out of sight
- Messages are plain language: "Saved. Undo with `km undo`." No hashes, branch names or conflict markers.
- First-run setup asks one yes or no question: keep a history of memory so changes can be undone?
- `km undo` reverses the last save by adding a new change. History is never rewritten.
- A message about a change that was set aside says what happened, why in one clause, and the next command, for example: "One close-out from Tuesday's session couldn't be saved: it changed the same line as another. Run `km status` to see both versions and pick one." The same sentence is used in `km status`, the desktop notification and the next session's greeting. Full detail (file, line, both versions) is shown only in `km status`. There is one fixed sentence per case: a clash, a failed check, and saving paused because git is missing. Each is tested in CI.
- `km status` and `km doctor` explain what is stuck and what to do next.
- Anything destructive asks first.

## Data handling
Runs git inside the memory folder and writes a queue folder and temporary copies on the local disk. No network access. Needs a CHANGELOG "Data handling" entry and a PRIVACY.md sentence at release.

## Tested so far (Windows, scratch repositories only)
- Changes to different lines both land; a same-line clash is detected and set aside.
- Two additions to the same log clash by default and merge cleanly with a union merge.
- A file held open exclusively by another program is not half-written, and a retry after it closes succeeds.
- A temporary git lock clears with a short retry. A lock left by a crash never clears by itself.
- Not tested: an editor with unsaved changes, and a file-sync client holding a file.

## Open questions
- Decided: hand edits are saved automatically after a two-minute quiet period (asking would stall the queue and the unattended background job). To test before release: an editor with unsaved text overwriting a landed change, and a file-sync client holding a file.
- Two notes that contradict each other on different lines merge without a clash. Detecting that is not covered here.

## Dependencies
#13 (this replaces its memory lock), #23, #34, #37.

## Done when
Two close-outs from different sessions land one after the other with both changes present; a clashing one is set aside with a reason while the next lands; no session waits; and these cases pass in CI.
