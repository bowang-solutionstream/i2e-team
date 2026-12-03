# I2E Team

The `i2e-opus-sonnet-lean` branch contains the Opus and Sonnet Issue-to-Edit
workflow for Claude Code, with the lean profile as its default. Install it, then
invoke `/i2e-opus-sonnet` with the issue, pull request, or change you want
delivered. Each workflow in this collection has its own branch:
[`i2e-opus-sonnet`](https://github.com/bowang-solutionstream/i2e-team/tree/i2e-opus-sonnet)
holds this workflow without the lean profile;
[`i2e-fable-opus-lean`](https://github.com/bowang-solutionstream/i2e-team/tree/i2e-fable-opus-lean)
and [`i2e-fable-opus`](https://github.com/bowang-solutionstream/i2e-team/tree/i2e-fable-opus)
hold the Fable and Opus workflow for Claude Code with and without it; and
[`i2e-astra-sol`](https://github.com/bowang-solutionstream/i2e-team/tree/i2e-astra-sol)
holds the Astra and Sol workflow for Codex.

The default **lean profile** keeps one Opus lead from scoping to proof, has Sonnet do
the building and the walk, and spends one fresh check before code and one after. The
checks run on Opus 5.5 unless a fixed rule moves one of them to Fable 5.2:

| Step | Agent | Responsibility |
| --- | --- | --- |
| 1 | Opus 5.5 lead: the session itself, or the `i2e-opus-lead` subagent | Fetch the library, scope the issue, and write the spec, plan, and task list. |
| 2 | Fresh Opus 5.5 Max plan check, or Fable 5.2 Max when the rule below picks it | Before any code, check that every deliverable has a deciding check, look for a simpler path, and find how the riskiest decisions, at most two, break. |
| 3 | One continuing Sonnet 5.5 Max worker, and another only for each parallel group on separate files | Build the tasks test-first; the lead keeps the critical tasks, reads each diff, and runs the tests. |
| 4 | Fresh Sonnet 5.5 High walker | Walk the running app through each deliverable, and save numbered screenshots with a proof table. |
| 5 | Fresh Opus 5.5 Max reviewer, or Fable 5.2 Max for a hard-to-reverse change | Give the one review round. The lead has the Critical, Required, and functional Optional findings fixed, proves each fix, and runs the tests and the walk again. |

At the end of scoping, the lead picks the checking model by a fixed rule and tells you
which model and why; you can change it. Fable 5.2 Max takes the plan check when the
change is hard to reverse, the plan has two or more decisions the lead is not sure
about, the work has about 15 or more tasks or spans several modules, or you make it a
priority. It takes the review only for a hard-to-reverse change, or when you ask.

You see the proof table and the screenshots before the pull request opens. The lean
profile has no second review round.

The **full profile** runs when you ask for it, or when you agree to it for a
migration, a saved format, an access boundary, a public API, or another
hard-to-reverse change:

| Role | Agent | Responsibility |
| --- | --- | --- |
| Decision lead | Opus 5.5 Max: the session itself, or the `i2e-opus-lead` subagent | Set the contract and plan, own the architecture and key invariants, and review the work. |
| Implementers | Sonnet 5.5 Max `i2e-sonnet-implementer` subagents | Implement bounded slices with test-first, property, and end-to-end proof; run in parallel only on separate files. |
| Repair takeover | Opus 5.5 Max | After two failed repair rounds, reassess and take over or narrow the slice. |
| Independent review | Fresh Opus 5.5 Max `i2e-opus-lead` | Review consequential changes against the requirements and raw evidence. |

In both profiles, if the same required check still fails after a third repair round,
the session stops that item and brings the evidence to you. At the end, it reports
what was proven, adds what it learned to the shared library as candidates, and merges
public-safe findings into the shared catalog at successful handoff.

The workflow is built on engineering practices from
[Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills). Credit to
Addy Osmani for the foundational engineering skillset; this branch adapts those
practices into a standalone Issue-to-Edit workflow. It is an independent adaptation,
not an official upstream release or endorsement.

## Start on another machine

You need Git, Python 3.10 or later, and Claude Code with subagent support and access
to `claude-opus-5-5` and `claude-sonnet-5-5`, and to `claude-fable-5-2` for the checks
that the rule moves to Fable. The lean walk also needs Node 22 or later and Chrome or
Chromium, unless the project has its own end-to-end setup.

```sh
git clone --branch i2e-opus-sonnet-lean https://github.com/bowang-solutionstream/i2e-team.git i2e-opus-sonnet-lean
cd i2e-opus-sonnet-lean
python3 scripts/install.py
python3 scripts/install.py --check
```

The installer copies the skill to `skills/i2e-opus-sonnet` and its subagent
definitions to `agents/i2e-opus-sonnet` inside `$CLAUDE_CONFIG_DIR`, or `~/.claude`
when that is unset, so every Claude Code session can use them. It has no third-party
dependency, does not contact the network, and changes no settings. Start a new
Claude Code session afterwards to load the skill and agents.

This branch and the `i2e-opus-sonnet` branch install the same skill name, so one
replaces the other. To switch, run `python3 scripts/install.py --update` from the
branch you want; the installer keeps the replaced copy in a backup.

The lean profile keeps its state in the spec files, so it works best when Claude Code
compacts long sessions well before the 1M-token limit. Set an auto-compact window of
about 400K tokens, for example `"autoCompactWindow": 400000` in
`~/.claude/settings.json`.

## The shared property and rule library

Before starting or resuming work, all three I2E workflows must fetch and validate the latest merged catalog from [main](https://github.com/bowang-solutionstream/i2e-team/tree/main) at intake. After successful delivery, the coordinator publishes public-safe properties and lessons from observed misses to their category branches and merges them into the catalog. A run with no new findings creates no commit. The [library guide](skills/i2e-opus-sonnet/references/library.md) covers the commands, evidence and retry behavior.

## Update

```sh
git pull --ff-only
python3 scripts/install.py --update
python3 scripts/install.py --check
```

Identical installs are no-ops. A different existing installation is refused unless
`--update` is given; each replaced bundle is kept under a timestamped run in
`.i2e-opus-sonnet-backups` inside the Claude config directory, and the installer
prints the backup path. If an installation fails partway, the installer puts back
what it replaced. `--dry-run` previews without writing, and `--check` is read-only.

## Maintain and validate

Edit the sources under `skills/`, not an installed copy. The `scripts/`, `tests/`,
and `library-template/` folders and the skill's `references/library.md` are shared
with the `i2e-fable-opus-lean` branch: make the same change on both branches.

```sh
python3 scripts/validate.py
python3 -m unittest discover -s tests -v
git diff --check
```

The validator checks the skill's structure and metadata, its exact subagents with
their pinned models and effort, the library guide, and local links. On this branch,
the tests cover the library tool and this skill's validation, installation, update,
and rollback. The full installer and validator tests need the pinned guides on the
`i2e-fable-opus-lean` branch and run there. These checks do not establish model quality
or cost savings; see [validation evidence](docs/validation.md). An optional
[GitHub Actions template](docs/github-actions-validate.yml) runs the same checks.

## Credits and license notices

- [Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills) provides
  the foundational practices. Its MIT license is retained in
  `skills/i2e-opus-sonnet/notices/`.
- [Pattern, Inc.'s code-mint](https://github.com/patterninc/code-mint) contributed
  the issue-refinement guidance; its Apache 2.0 license is retained in the same
  folder.
- The verification practices adapt Addy Osmani's
  [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/).

The skill's [NOTICE.md](skills/i2e-opus-sonnet/NOTICE.md) records source revisions
and adaptation details. No repository-wide license is declared for the original
orchestration and tooling, and this adaptation does not relicense them. This branch
continues the `i2e-opus-sonnet` branch of the `bowang-solutionstream/i2e-fable-opus`
repository.
