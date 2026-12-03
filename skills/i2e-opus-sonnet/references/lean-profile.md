# Lean profile

The lean profile is the default for implementation. The Opus lead scopes the change
and writes the spec, plan, and task list. One fresh plan check reads them before any
product code. One continuing Sonnet worker builds the tasks, and more workers run
only for parallel groups on separate files. A Sonnet walker collects screenshot proof
of each deliverable, and one fresh review closes the run. Both checks run on Opus 5.5,
unless a fixed rule moves one of them to Fable 5.2. The lean profile has no second
review round.

## Choose the profile

Use the lean profile for implementation unless the user asks for the full profile.
Propose the full profile, and wait for the user's answer, when the change includes a
data migration or a change to a saved format, an authentication, permission, or
tenant boundary, a public API or schema that other teams use, a deletion of user
data, or an irreversible external effect. Record the profile and the reason in the
run record. Read-only requests and tiny edits stay proportionate, as the skill says.

## Choose the checking model

The plan check and the review run on Opus 5.5 by default, as `i2e-opus-plan-check`
and `i2e-opus-lean-reviewer`. Fable 5.2 costs more per token, so the lead moves a
check to Fable only by this rule, once the spec, plan, and tasks are written:

- The plan check runs on Fable, as `i2e-fable-escalated-plan-check`, when at least
  one of these holds:
  - **Hard to reverse.** The change includes a data migration or a change to a saved
    format, an authentication, permission, or tenant boundary, a public API or schema
    that other teams use, a deletion of user data, or an irreversible external effect.
  - **Unsure decisions.** `plan.md` has two or more decisions that the lead is not
    sure about: two designs that both look right, or a behavior that neither the spec
    nor the code settles. Mark them in `plan.md`.
  - **Large.** `tasks.md` has about 15 or more tasks, or the change touches several
    modules or layers that must agree.
  - **Priority.** The user marks the change as a priority or asks for Fable.
- The review runs on Fable, as `i2e-fable-escalated-reviewer`, only when the change is
  hard to reverse or the user asks for it.

Decide from the spec files, not from how sure the plan feels: an author tends to rate
its own plan as safer than it is. Write the choice and the condition that decided it
in `plan.md` and the run record, and tell the user in one line before the check
starts; the user can change it. Give a Fable check the condition in its packet, so
that it looks there first. A hard-to-reverse change also makes the lead propose the
full profile; this rule applies when the user keeps the lean profile.

## 1. Library and intake

Run the library fetch first, as the skill says. Record the contract: the request and
its authority, the owned scope, the repository guidance, and the acceptance criteria.
Record the verification assets: the test, build, and lint commands, a verify skill or
end-to-end setup, `REVIEW.md`, and how to start the app with test data. Read the
matching library entries. Adopted properties are test candidates and adopted rules
are review focus; give candidate entries to the plan check and the reviewer, labeled
as suggestions.

## 2. Scope and spec

The root session is the Opus lead when it runs `claude-opus-5-5`. Record the effort
that its environment or the user states, or record it as unknown. If the root runs
another model, start one `i2e-opus-lead` as the lead for the whole run and continue it
with SendMessage, as [model routing](model-routing.md#runtime-and-roles) describes.
The root then relays tools, starts the subagents that the lead asks for, and
integrates their work without duplicating the lead's planning.

The lead investigates the issue and the code, then writes the spec files where the
repository keeps them. In a Spec Kit repository, use its commands to write `spec.md`,
`plan.md`, `tasks.md`, and `quickstart.md` under `specs/<feature>/`. In other
repositories, write the same files in the private run directory.

- `spec.md`: the deliverables as numbered acceptance scenarios, each one testable as
  written, and what is out of scope.
- `plan.md`: the approach, the files to change, each nontrivial decision with an ID
  and its reason, the tests for each scenario, and the walk: the screens, the test
  data, and the sizes.
- `tasks.md`: small tasks with checkboxes and the files that each task touches. Mark
  with `[P]` the groups that can run in parallel because their files do not overlap.
  Mark the tasks that the lead keeps: a critical part, such as an uncertain
  migration, a concurrency defect, or another consequential invariant.

Keep the state in these files, not only in the conversation: tick each task when it is
done, and add each later decision to `plan.md`. Then a compaction loses little. The
profile works best with an auto-compact window of about 400K tokens
(`autoCompactWindow` in the Claude Code settings), so the session compacts well before
its context gets slow and costly. The skill does not change settings.

When the spec files are written, choose the checking model as
[the rule](#choose-the-checking-model) says.

## 3. Plan check

After `tasks.md` is written and before any product code, start one fresh
`i2e-opus-plan-check`, or `i2e-fable-escalated-plan-check` when the rule picks Fable.
Give it the absolute paths of the spec files and of the source files they name, the
matching library entries, `REVIEW.md` when it exists, and, for a Fable check, the
condition that chose it. Do not give it the conversation. It answers three questions:
does the plan meet every deliverable with a check that can decide it, is there a
simpler path, and how do the riskiest decisions, at most two, break. It also checks
that the tasks can be handed to workers.

Update the spec, plan, and tasks for every Required finding. Record the reason for
each Optional finding that you do not take. There is no second check. If a finding
forces a different design or scope, tell the user before you build.

## 4. Build

Sonnet builds the tasks; the lead keeps the decisions and the integration. Start one
`i2e-sonnet-lean-worker` with the task IDs of the first group, the files it owns, the
paths of the spec files, the test commands, and the known risks. Continue the same
worker with SendMessage for each later group, so that it keeps what it has read.
Start another worker only for a `[P]` group whose files do not overlap with open work,
so that the groups run at the same time. The lead builds only the tasks it kept, and
a task too small to be worth a packet. Every behavioral task is test-first: RED at
the intended assertion, then GREEN on the same unchanged test. Follow
[engineering guidance](engineering.md) for the touched surface.

When a worker reports, read its diff and its test assertions, run its tests, and tick
its tasks. Send a defect back to the worker that owns the files as one repair packet.
After two unsuccessful repair rounds, the lead reassesses the task and takes it over
or narrows it. If the same check still fails after a third round, stop that item and
bring the evidence to the user.

## 5. Walk

When the build is green, start one fresh `i2e-sonnet-lean-walker`. Give it the
deliverables (the acceptance scenarios and the quickstart steps), how to start or
reach the running app and its test data, the sizes, the output folder, the private
run directory, and the absolute path of the [walk guide](walk.md). Use the folder
that the repository uses for walk screenshots, such as `specs/<feature>/walk/`. If it
has none, use `walk/` in the private run directory, and ask the user before you commit
images. For a change with no user-facing or integration behavior, record why there is
no walk.

A FAIL row is a defect to fix; it is not a reason to retake the screenshot. After the
fix, continue the same walker to run its walk again.

## 6. Rebase and full checks

Right before the review, rebase onto the current base branch, so that the review sees
the code that this change will merge into. Then run the full test suite, build, and
linter once. If the rebase brought in changes near this work, run the walk again.

## 7. One review

Start one fresh `i2e-opus-lean-reviewer`, or `i2e-fable-escalated-reviewer` when the
rule picks Fable for the review. It must not be the lead or a session that wrote the
plan or the code. Give it the absolute paths of the spec files, the plan-check
findings and what happened to each, the diff against the base, the raw output of the
full checks, the walk folder and its `README.md`, `REVIEW.md` when it exists, the
matching library rules, the path of [verification](verification.md), and, for a
Fable review, the reason for it.

Each finding has a severity and an "affects function" flag. Fix every must-fix
finding: each Critical and Required finding, and each Optional finding that affects
function. Send the fixes to the worker that owns the files as one repair packet, or
make a small fix in the lead. Prove each fix with a test (RED before the fix when it
is behavioral) or a walk step. List the Nits and the other Optional findings as
follow-ups in the pull request. If you disagree with a must-fix finding, record why
and tell the user; do not drop it silently.

There is no second round. After a REVISE, or when a fix grows beyond what the
reviewer described, tell the user and ask whether to run one more review round. Take
a BLOCK to the user with its evidence.

## 8. Run the checks again

After the fixes, run the affected tests, then the full suite, build, and linter once,
and continue the walker to run the walk again on the final candidate. Proof from an
earlier candidate does not count.

## 9. Collect the proof

The lead confirms each deliverable on the final candidate and completes the walker's
`README.md` into the proof table:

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
effort, and agent ID), the checking model of the plan check and of the review with
the condition that chose it, the plan-check and review findings with what happened
to each, the follow-ups, and the usage when it is available. Report an APPROVE whose
fixes were proven by tests and the walk, but not reviewed again, in those words.
