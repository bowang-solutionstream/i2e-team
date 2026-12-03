# Opus 5.5 Max / Sonnet 5.5 Max routing

## Runtime and roles

Use runtime-provided model and effort identifiers. The workflow requests
`claude-opus-5-5` with `max` effort and `claude-sonnet-5-5` with `max` effort,
`claude-sonnet-5-5` with `high` effort for the lean walker, and `claude-fable-5-2`
with `max` effort for a lean check that the
[checking-model rule](lean-profile.md#choose-the-checking-model) moves to Fable. In
Claude Code a subagent's model and effort come from its definition. The bundled
definitions pin them, and the package installer registers them as user-level agents:

| Agent | Model / effort | Tools | Profile and use |
| --- | --- | --- | --- |
| [`i2e-opus-lead`](../agents/i2e-opus-lead.md) | Opus 5.5 / max | All | Both: the lead, when the root is not Opus |
| [`i2e-sonnet-implementer`](../agents/i2e-sonnet-implementer.md) | Sonnet 5.5 / max | All | Full: bounded implementation slice |
| [`i2e-opus-plan-check`](../agents/i2e-opus-plan-check.md) | Opus 5.5 / max | Read-only | Lean: plan check before code |
| [`i2e-sonnet-lean-worker`](../agents/i2e-sonnet-lean-worker.md) | Sonnet 5.5 / max | All but Agent | Lean: task groups |
| [`i2e-sonnet-lean-walker`](../agents/i2e-sonnet-lean-walker.md) | Sonnet 5.5 / high | All but Agent | Lean: screenshot walk and proof table |
| [`i2e-opus-lean-reviewer`](../agents/i2e-opus-lean-reviewer.md) | Opus 5.5 / max | Read-only | Lean: one main code review |
| [`i2e-fable-escalated-plan-check`](../agents/i2e-fable-escalated-plan-check.md) | Fable 5.2 / max | Read-only | Lean: plan check, when the rule picks Fable |
| [`i2e-fable-escalated-reviewer`](../agents/i2e-fable-escalated-reviewer.md) | Fable 5.2 / max | Read-only | Lean: the review, when the rule picks Fable |

Read-only subagents may use only Read, Grep, and Glob; their definitions also deny
Edit, Write, NotebookEdit, Bash, Agent, WebFetch, and WebSearch. The lean worker and
walker keep the session's tools except Agent, so only the coordinator starts
subagents. Leave `model` and `effort` unset in Agent calls so the definitions supply
both. Verify the effective model and effort in `/tasks` or runtime metadata when
available. Check for environment overrides or managed caps if the runtime reports
different values.

Confirm that the agent types the profile uses are available before delegating. A
missing type means an
incomplete installation: report it, and install the bundled definitions only when
authorized; a new session may be needed to load them. If the runtime cannot run the
requested pairing, explain the limitation; continue useful non-model-dependent
work and obtain a user-selected fallback before representing another profile as
the requested hybrid. A skill does not provide model access, subscriptions, or quota.

If the root is already Opus 5.5 at max effort, it is the decision lead; in the lean
profile, Opus 5.5 at any effort is the lead, with the effort recorded as stated or as
unknown. Otherwise, create one `i2e-opus-lead` with a focused contract/discovery task
and continue it with SendMessage for the whole run; in the full profile, reuse it for
ordinary review. The root relays tools and integrates work without duplicating the
lead's planning. Current-agent direct work remains appropriate for tiny tasks and
non-implementation requests; report that exception honestly.

In the lean profile, the lead writes the spec, plan, and task list; a fresh
`i2e-opus-plan-check` checks them before code; one continuing
`i2e-sonnet-lean-worker` builds the tasks, with another worker only for each `[P]`
group on separate files; a fresh `i2e-sonnet-lean-walker` collects the screenshot
proof; and a fresh `i2e-opus-lean-reviewer` gives the one review. When the
[checking-model rule](lean-profile.md#choose-the-checking-model) picks Fable, the
lead starts `i2e-fable-escalated-plan-check` or `i2e-fable-escalated-reviewer` in
place of the Opus check. The [lean profile guide](lean-profile.md) says what each
packet holds.

Opus owns the contract, architecture, cross-module invariants, material scope
changes, and final judgment. Sonnet implements stable, bounded work, writes relevant
tests, and repairs local failures. For an uncertain migration, concurrency defect,
tenant boundary, or other consequential invariant, Opus investigates and can
implement the critical part; delegate only the separable settled portion.

## Delegation packet

Give each worker the objective, exact base/worktree, owned files or module, relevant
pattern, invariants and exclusions, acceptance-to-proof map, the repository's
verification assets and `REVIEW.md` when relevant, the matching library entries and
the absolute path of the library guide, allowed commands and actions, and unresolved
questions. Include direct source pointers so it can inspect necessary dependencies;
an evidence capsule is not a ban on useful investigation. Subagents do not inherit
this skill, so point them by path to the bundled references they need, such as the
review standard for a reviewer. Tell workers they share the codebase and must
preserve others' changes. Do not fork the whole conversation just to populate a task
packet.

For Claude Code's Agent tool, the relevant fields are:

```json
{
  "description": "Implement pagination slice",
  "subagent_type": "i2e-sonnet-implementer",
  "prompt": "The task-specific contract, owned paths, evidence, and verification."
}
```

In the full profile, start a separate `i2e-sonnet-implementer` for each slice that
needs one; implementers with disjoint write ownership can run in parallel. In the
lean profile, select `i2e-sonnet-lean-worker` instead, and continue the same worker
with SendMessage for the next task group and for repair packets. For a separate decision lead or
fresh critical reviewer, select `i2e-opus-lead` and a fresh bounded context. Follow
the actual tool schema if different. Use subagents rather than starting user-visible
sessions unless the user asks for one. The root owns worker spawning, integration,
and relay. Workers request additional help through the root so overlapping work and
repeated investigation remain visible. Do not spend a slot on duplicate verification
of unchanged inputs.

## Review and repair

Each Sonnet worker returns changed files, decisions, acceptance/proof mapping,
commands and outcomes, unresolved concerns, its reported model, and usage metadata
when available.
Opus reads the actual production diff and important test assertions, including
omitted behavior. In the full profile, reuse the lead promptly for ordinary review,
and for consequential changes use an independent `i2e-opus-lead` reviewer with the
requirements, raw diff, and evidence; avoid feeding it the author's approval
conclusion as its task. In the lean profile, the lead reads each worker's diff as it
integrates, and the fresh lean reviewer, Opus or Fable by the checking-model rule,
gives the one review of the final candidate.

Consolidate material findings into one repair packet per affected slice and return
ordinary fixes to the Sonnet worker that owns it. After two unsuccessful rounds, or
earlier evidence of a misunderstood invariant, Opus diagnoses the cause, corrects
the contract, and takes over or reassigns a smaller settled slice. If the same
required check still fails after a third round, stop that item and bring the
evidence to the user. Do not create an endless relay or use the repair count as a
completion condition. Parallel workers must have disjoint write ownership;
shared-contract changes happen before dependent implementation.

## Cost accounting

Optimize cost per accepted result. A lean run starts two fresh checking subagents
(the plan check and the one review, on Opus unless the checking-model rule picks
Fable), one continuing Sonnet worker, more workers only for `[P]` groups, and one
Sonnet walker. Record which model each check used and the condition that chose
Fable. Record actual model/effort, input/cached/output usage, reasoning usage if
exposed, elapsed time, repair count, and proof quality.
Include root coordination, workers, reviews, retries, and evaluation in comparisons.
Do not count cached input twice, or add reasoning output twice when the provider
already includes it in output. State missing usage as unavailable. Estimated rate
card credits are not observed account charges or quota savings; date the rate card.
Measure Opus/Sonnet quality and cost on the same tasks before comparing it with
earlier routing profiles.
