# Package maintenance

This branch of the i2e-team collection, `i2e-opus-sonnet-lean`, holds the
`i2e-opus-sonnet` skill with the lean profile as its default. Its source of truth is
`skills/i2e-opus-sonnet/`, including its subagent definitions under
`agents/`. The skill must install and run on its own. Keep conditional detail in the
bundled references and load only what the task needs.

Preserve the model and role contract: Opus leads, decides, and reviews, and Sonnet
implements. In the default lean profile, the Opus lead writes the spec, plan, and task
list; a fresh Opus plan check reads them before code; one continuing Sonnet worker
builds the tasks, with more only for parallel groups on separate files; a Sonnet
walker collects the screenshot proof; and one fresh Opus review round closes the run.
Fable 5.2 takes the plan check or the review only under the checking-model rule in
`references/lean-profile.md`. In the full profile, which runs on request, the Opus
lead reviews each Sonnet slice until approval, with a fresh Opus reviewer for
consequential changes. Keep the subagents' pins and tool limits, user authority,
repository requirements, and honest completion states.

`scripts/`, `tests/`, `library-template/`, `.gitignore`,
`docs/github-actions-validate.yml`, and `references/library.md` are shared with the
`i2e-fable-opus-lean` branch; make the same change on both branches. Library entries are
user data: they live in the library repository, never in this one. Do not add
credentials, customer examples, machine-specific paths, or private run logs.

Validate with `python3 scripts/validate.py`. For installer, validator, or library
tool changes, also run `python3 -m unittest discover -s tests -v` here and on the
`i2e-fable-opus-lean` branch, where the full installer and validator tests run.
Behavioral scenario runs are separate from these structural checks; do not claim
model quality or cost savings from them.
