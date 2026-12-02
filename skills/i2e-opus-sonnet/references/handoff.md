# Handoff and authorized shipping

Match completion to the requested mode. Learning ends with an evidence-backed
explanation; scoping ends with an actionable contract; review ends with findings
and readiness; implementation ends with verified requested behavior; shipping
includes the authorized remote/runtime outcome. Do not append new phases just
because tooling can perform them.

Report outcome, changed surfaces, relevant proof, actual model/effort routing,
material repairs, and remaining limits. Include external actions and exact readback
when performed. Omit empty fields. Distinguish complete, incomplete required proof,
and work blocked on a concrete decision or access constraint. Name the end-to-end
flows, properties, and differential checks run, with their evidence and any proof
gap, the library entries added or updated, and any rules proposed for repeated
misses. For a lean run, report what the
[lean profile guide](lean-profile.md#close-the-run) lists, with the proof table first.

For an interrupted task, preserve a compact continuation record: current revision,
owned scope, completed criteria, still-valid checks, pending repairs, next action,
and existing authorization. Resume from that record rather than rediscovering or
discarding completed work. Pause all active workers when the user requests a pause.

## GitHub and release actions

Use the user's existing authority for the requested commit, push, PR, issue, or
release workflow. Check the exact account/repository/branch and preserve unrelated
work. Prepare the reviewable result before requesting any genuinely missing
approval. Do not invent an approval rule or waive an actual repository requirement.
Record how a commit was verified in its message, for example a `Verified:` trailer,
including `none`.

Read back issue/PR writes, links and head revision; inspect required CI against
that revision. A child PR uses a closing keyword only when it satisfies all child
criteria. Keep parents open until their own criteria and closure authority are met.
The latest CI status on another revision is not evidence for this patch.

If shipping is requested and authorized, follow the approved environment and
release process. Record merge revision, deployment identifier, deployed runtime
revision when exposed, health/user-flow results, observation interval, and rollback
trigger/owner where needed. Mark unavailable provenance explicitly. If the requested
outcome includes deployment or observation, local green tests alone are incomplete.
Perform rollback only within the approved action boundary; preserve evidence.

Use the product's monitoring or wait mechanism for ongoing observation. Record
lessons when useful for this task, but do not silently promote one incident into
global skill policy or change unrelated repositories.
