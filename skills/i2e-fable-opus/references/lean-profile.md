# Lean profile

The lean profile is the default for implementation. One continuing Opus working
session scopes, specs, builds, and proves the change. One fresh Fable plan check reads
the spec before any product code. Sonnet workers take only the task groups that the
working session delegates. A Sonnet walker collects screenshot proof of each
deliverable, and one Fable review closes the run. The lean profile has no Fable
planner, no doubt review, no security audit, and no second review round.

## Choose the profile

Use the lean profile for implementation unless the user asks for the full profile.
Propose the full profile, and wait for the user's answer, when the change includes a
data migration or a change to a saved format, an authentication, permission, or
tenant boundary, a public API or schema that other teams use, a deletion of user
data, or an irreversible external effect. Record the profile and the reason in the
run record. Read-only requests and tiny nonbehavioral edits stay proportionate, as the
skill says.

## 1. Library and intake

Run the library fetch first, as the skill says. Record the contract: the request and
its authority, the owned scope, the repository guidance, and the acceptance criteria.
Record the verification assets: the test, build, and lint commands, a verify skill or
end-to-end setup, `REVIEW.md`, and how to start the app with test data. Read the
matching library entries. Adopted properties are test candidates and adopted rules
are review focus; give candidate entries to the plan check and the reviewer, labeled
as suggestions.

## 2. Scope and spec

The root session is the working session when it runs `claude-opus-5-5`. Record the
effort that its environment or the user states, or record it as unknown. If the root
runs another model, start one `i2e-opus-implementer` as the working session, as
[model routing](model-routing.md#root-and-the-continuing-working-session) describes.

Investigate the issue and the code, then write the spec files where the repository
keeps them. In a Spec Kit repository, use its commands to write `spec.md`, `plan.md`,
`tasks.md`, and `quickstart.md` under `specs/<feature>/`. In other repositories,
write the same files in the private run directory.

- `spec.md`: the deliverables as numbered acceptance scenarios, each one testable as
  written, and what is out of scope.
- `plan.md`: the approach, the files to change, each nontrivial decision with an ID
  and its reason, the tests for each scenario, and the walk: the screens, the test
  data, and the sizes.
- `tasks.md`: small tasks with checkboxes and the files that each task touches. Mark
  with `[P]` the groups that can run in parallel because their files do not overlap.

Keep the state in these files, not only in the conversation: tick each task when it is
done, and add each later decision to `plan.md`. Then a compaction loses little. The
profile works best with an auto-compact window of about 400K tokens
(`autoCompactWindow` in the Claude Code settings), so the session compacts well before
its context gets slow and costly. The skill does not change settings.

## 3. Plan check

After `tasks.md` is written and before any product code, start one fresh
`i2e-fable-plan-check`. Give it the absolute paths of the spec files and of the
source files they name, the matching library entries, and `REVIEW.md` when it exists.
Do not give it the conversation. It answers three questions: does the plan meet every
deliverable with a check that can decide it, is there a simpler path, and how do the
riskiest decisions, at most two, break.

Update the spec, plan, and tasks for every Required finding. Record the reason for
each Optional finding that you do not take. There is no second check. If a finding
forces a different design or scope, tell the user before you build.

## 4. Build

Build in the working session. Follow [engineering guidance](engineering.md): write
the test first for each behavioral task (RED, then GREEN on the same unchanged test),
run the targeted tests while you work, and tick each task when it is done.

Delegate when `tasks.md` has about 15 or more open tasks, or `[P]` groups whose files
do not overlap. Give each group to a fresh `i2e-sonnet-worker` with the task IDs, the
files it owns, the paths of the spec files, the test commands, and the known risks.
Workers run in parallel only on separate files. When a worker reports, read its diff,
run its tests, and tick its tasks. The working session keeps the integration and the
decisions.

## 5. Walk

When the build is green, start one fresh `i2e-sonnet-walker`. Give it the
deliverables (the acceptance scenarios and the quickstart steps), how to start or
reach the running app and its test data, the sizes, the output folder, the private
run directory, and the absolute path of the [walk guide](walk.md). Use the folder
that the repository uses for walk screenshots, such as `specs/<feature>/walk/`. If it
has none, use `walk/` in the private run directory, and ask the user before you commit
images. For a change with no user-facing or integration behavior, record why there is
no walk.

A FAIL row is a defect for the working session to fix; it is not a reason to retake
the screenshot. After the fix, continue the same walker to run its walk again.

## 6. Rebase and full checks

Right before the review, rebase onto the current base branch, so that the review sees
the code that this change will merge into. Then run the full test suite, build, and
linter once. If the rebase brought in changes near this work, run the walk again.

## 7. One review

Start one fresh `i2e-fable-lean-reviewer`. Give it the absolute paths of the spec
files, the plan-check findings and what happened to each, the diff against the base,
the raw output of the full checks, the walk folder and its `README.md`, `REVIEW.md`
when it exists, the matching library rules, and the path of
[verification](verification.md).

Each finding has a severity and an "affects function" flag. Fix every must-fix
finding: each Critical and Required finding, and each Optional finding that affects
function. Prove each fix with a test (RED before the fix when it is behavioral) or a
walk step. List the Nits and the other Optional findings as follow-ups in the pull
request. If you disagree with a must-fix finding, record why and tell the user; do not
drop it silently.

There is no second round. After a REVISE, or when a fix grows beyond what the
reviewer described, tell the user and ask whether to run one more review round. Take
a BLOCK to the user with its evidence.

## 8. Run the checks again

After the fixes, run the affected tests, then the full suite, build, and linter once,
and continue the walker to run the walk again on the final candidate. Proof from an
earlier candidate does not count.

## 9. Collect the proof

The working session confirms each deliverable on the final candidate and completes the
walker's `README.md` into the proof table:

| # | Deliverable | Screenshots | Tests | Result |
| --- | --- | --- | --- | --- |
| 1 | A scenario from `spec.md` | The numbered screenshots | The test IDs | PASS on the final commit |

Under the table, list each must-fix finding with its fix and proof, then the
follow-ups, then anything not proven. A deliverable without a passing test or a
screenshot on the final candidate is not done: name the gap.

Show the user the table and the screenshots before the pull request opens, and open it
after their OK, unless they said to open it without this check. In the pull request,
include the table and link each screenshot by its URL at the pushed head commit, so
that the images show in the description.

## Close the run

The run is complete when every deliverable has passing proof on the final candidate,
the review verdict is APPROVE, and every must-fix finding is fixed and proven. Then
write `handoff.json` and run the reflection, as the [library guide](library.md)
describes. The review file is the reviewer's APPROVE report, and the checks include
the full-suite output and the walk's `README.md`. A run without an APPROVE, such as a
REVISE that the user chose not to review again, does not publish to the library.

Report the outcome, the proof table, the actual routing (each subagent's role, model,
effort, and agent ID), the plan-check and review findings with what happened to each,
the follow-ups, and the usage when it is available. Report an APPROVE whose fixes were
proven by tests and the walk, but not reviewed again, in those words.
