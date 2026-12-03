---
name: i2e-opus-sonnet
description: Run an Issue-to-Edit workstream in which Opus 5.5 leads, decides, and reviews, and Sonnet 5.5 implements. In the default lean profile the Opus lead writes the spec, plan, and task list, a fresh Opus plan check reads them before code, a continuing Sonnet worker builds the tasks, a Sonnet walker saves screenshot proof of each deliverable, and one fresh Opus review closes the run; by a fixed rule, Fable 5.2 takes the plan check of a hard-to-reverse, uncertain, large, or priority change, and the review of a hard-to-reverse one. The full profile, on request, has Opus review each Sonnet slice until approval. Use for /i2e-opus-sonnet, requests for the i2e-opus-sonnet workflow, issues, PRs, and repository changes where Opus leads and Sonnet implements, or reflecting on the shared i2e property and rule library.
---

# I2E Opus Sonnet

First, run the [library fetch](scripts/fetch_library.py) before project inspection, planning, dispatch or edits on every new or resumed invocation. Continue only after the latest properties and rules from `main` validate. Record the fetched revision and selected IDs. At successful handoff, reflect on verified findings and publish any new public-safe properties or rules. An empty or duplicate reflection creates no commit. Follow the [intake and handoff procedure](references/library.md).

Deliver the requested outcome with one continuing Issue-to-Edit contract. This
package contains the workflow, issue, engineering, verification, walk, and handoff
guidance and eight pinned subagents; no other workflow skill or issue-to-edit
repository is required. Repository-specific instructions and acceptance requirements
still apply.

The engineering workflow foundations credit
[Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills), adapted
here for standalone I2E orchestration. See [credits and license notices](NOTICE.md)
for the retained upstream attribution; no upstream installation is required.

## Roles

| Profile | Phase | Model / effort | Runs in |
| --- | --- | --- | --- |
| Both | Intake, contract, decisions, integration, proof, handoff | `claude-opus-5-5` | The root session, or one continuing `i2e-opus-lead` |
| Lean | Plan check of the spec, plan, and tasks, before code | `claude-opus-5-5` / `max` | `i2e-opus-plan-check` |
| Lean | The plan check, when the [checking-model rule](references/lean-profile.md#choose-the-checking-model) picks Fable | `claude-fable-5-2` / `max` | `i2e-fable-escalated-plan-check` |
| Lean | Building the tasks, test-first | `claude-sonnet-5-5` / `max` | One continuing `i2e-sonnet-lean-worker`; another only for each `[P]` group |
| Lean | Walk of the running app with numbered screenshots | `claude-sonnet-5-5` / `high` | `i2e-sonnet-lean-walker` |
| Lean | One main code review | `claude-opus-5-5` / `max` | `i2e-opus-lean-reviewer` |
| Lean | The review, when the same rule picks Fable | `claude-fable-5-2` / `max` | `i2e-fable-escalated-reviewer` |
| Full | Bounded implementation slices | `claude-sonnet-5-5` / `max` | `i2e-sonnet-implementer` |
| Full | Review of each slice until approval; a fresh reviewer for consequential changes | `claude-opus-5-5` / `max` | The lead, or a fresh `i2e-opus-lead` |

The root session coordinates: it dispatches the subagents, relays results, asks the
user, and keeps the run record. It is also the lead when it runs Opus 5.5: at max
effort in the full profile, and at any effort in the lean profile, recorded as stated
or as unknown. Otherwise one `i2e-opus-lead` is the lead for the whole run. Read
[model routing](references/model-routing.md) before dispatch and verify that each
agent type is available.

## Start with the requested outcome

Classify the request as learning, issue scoping, implementation, review, or shipping.
An implementation request authorizes the relevant local edits and verification;
do not turn it into a planning-only response. An audit or explanation stays read-only.
Use routine repository conventions to resolve ordinary details. Ask only for a
missing decision that materially changes the outcome or an action's authority.

Inspect the worktree and applicable repository guidance, then the relevant source,
issue, or PR. Note the repository's verification assets, such as a `verify` skill, a
feature map, or `REVIEW.md`, and look up the matching properties and rules in the
shared [library](references/library.md). Use the revision fetched before this invocation and record the relevant IDs. Read enough to establish the behavior and
proof; do not tour every document. Preserve unrelated changes. For substantial work,
maintain one compact record using [the run record](templates/run-record.md); reuse
it across agents. Tiny edits need only a clear outcome and proportionate evidence.

Carry forward applicable user authorization from this session and existing
workflow records. Invocation chooses the workflow; it does not grant unrelated
external actions. Do not seek the same permission again. Keep a material missing
approval confined to the affected action while completing independent authorized
work. See [issue and authority guidance](references/issue-contract.md) when
scoping, splitting, or working from an issue.

Teammate takeovers are supported. An issue's creator, assignee, or previous I2E
lane is coordination context, not an exclusive work lock or an extra approval gate.

Substantial implementation uses the lean profile. Use the full profile when the user
asks for it, or when they agree to it after you propose it for a migration, a saved
format, an access boundary, a public API, a deletion of user data, or an irreversible
external effect ([choose the profile](references/lean-profile.md#choose-the-profile)).
Keep tiny edits, explanation, scoping, and ordinary review in the current agent when
delegation offers no material benefit; disclose actual execution. Never silently
substitute a model or report routing or a profile that did not happen.

## Lean profile (default)

Follow the [lean profile guide](references/lean-profile.md) step by step.

1. The Opus lead runs the library fetch and sets the contract: the request and
   authority, the owned scope, the acceptance criteria, the verification assets, and
   the matching library entries.
2. It investigates and writes `spec.md` (numbered, testable acceptance scenarios),
   `plan.md` (approach, decisions with IDs, tests, and the walk), and `tasks.md`
   (tasks with their files, `[P]` on parallel groups, and the critical tasks it
   keeps), in the repository's Spec Kit folder or the private run directory. The
   state lives in these files. It then picks the checking model by the
   [rule](references/lean-profile.md#choose-the-checking-model): Opus by default, and
   Fable 5.2 for the plan check of a hard-to-reverse, uncertain, large, or priority
   change and for the review of a hard-to-reverse one. It records the choice and tells
   the user.
3. One fresh plan check, on the chosen model, reads only those files and the code they
   name. It checks every deliverable for a deciding check, looks for a simpler path,
   and finds how the riskiest decisions, at most two, break. The lead updates the plan
   for each Required finding. There is no second check.
4. One continuing Sonnet worker builds the tasks test-first, group by group; another
   worker runs only for a `[P]` group on separate files. The lead builds the tasks it
   kept, reads each diff, runs the tests, and ticks the tasks.
5. A fresh Sonnet walker walks the running app through each deliverable, saves
   numbered screenshots in the repository's walk folder, such as
   `specs/<feature>/walk/`, and writes the proof table in its `README.md`
   ([walk guide](references/walk.md)).
6. The lead rebases onto the base branch, then runs the full test suite, build, and
   linter once.
7. One fresh lean reviewer, on the chosen model, gives the only review round. The lead
   has each Critical and Required finding and each Optional finding that affects
   function fixed, proves each fix, and lists the rest as follow-ups.
8. It runs the affected tests, the full checks, and the walk again on the final
   candidate.
9. It completes the proof table (each deliverable, its screenshots, its tests, and
   the result on the final commit), shows the user the table and screenshots before
   the pull request opens, and closes the run as the guide describes.

## Full profile (on request)

The full profile has the Opus lead review each Sonnet slice, with repair rounds until
it approves, and a fresh Opus reviewer for consequential changes.

Use **claude-opus-5-5 / max** for the decision lead and review, and
**claude-sonnet-5-5 / max** for bounded implementation, through the bundled
`i2e-opus-lead` and `i2e-sonnet-implementer` subagents. Verify actual runtime support
and use [model routing](references/model-routing.md) before delegating. If the
coordinator already is Opus 5.5 at max effort, plan and review locally; do not
introduce another planner.

Opus owns unresolved architecture and consequential invariants, and can implement a
critical portion directly. Each Sonnet implementer receives a cohesive write scope,
the contract, relevant evidence, and verification commands. When the work splits
into several cohesive slices, multiple Sonnet implementers may each own one; run them
in parallel only for independent write sets. The coordinator integrates and owns the
final result.

## Implement, prove, and finish

These rules apply to both profiles. Read
[engineering guidance](references/engineering.md) when implementing and apply
the entries relevant to the touched surface. Use existing patterns and small
reviewable changes. A failed local test is evidence to diagnose and repair within
scope, not an automatic request for renewed permission. Follow
[verification and review](references/verification.md) to choose proof and review
depth. Prove user-facing and integration behavior end to end on the running system,
and add property or differential tests where they fit
([verification loops](references/verification-loops.md)). Retain all required
repository gates; repeated checks need a changed input, new failure, or unresolved
concern.

After two unsuccessful repair rounds, Opus reassesses the contract and takes over or
narrows the worker assignment. Escalation changes who solves the problem; it does
not declare the task finished or automatically end authorized work. If the same
required check still fails after a third round, stop that item and bring the
evidence to the user.

Complete only when the requested acceptance criteria and required proof are
satisfied and the appropriate reviewer approves the actual final state; a lean run
closes as its [guide](references/lean-profile.md#close-the-run) describes. Missing
required proof means incomplete, with the precise gap recorded. A model verdict is
judgment, not permission to release. Perform authorized issue/PR/ship actions with
readback under [handoff and shipping](references/handoff.md). Report the outcome,
evidence, actual routing, material repairs, and remaining limits without empty
checklist fields or invented cost savings. After successful delivery, run [post-delivery reflection](references/library.md#reflect-at-successful-handoff). Publish public-safe candidates to the category branches, then record the merge to `main`, a no-change result, or a pending update. A request to reflect on
the library follows [the library guide](references/library.md) and changes no
project repository.
