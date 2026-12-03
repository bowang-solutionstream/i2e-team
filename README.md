# I2E Refactor Scan

`$i2e-refactor-scan` finds and ranks opportunities across performance, code simplicity, edge cases, architecture, and engineering polish. The assessment is read-only and returns evidence and a verification check for each proposed change.

Open this branch in a fresh Codex session and invoke `$i2e-refactor-scan /absolute/path/to/project`. To invoke it directly from other checkouts, copy the [skill folder](.agents/skills/i2e-refactor-scan) into your Codex user skills directory.

Each finding can become a scoped I2E task. The [skill instructions](.agents/skills/i2e-refactor-scan/SKILL.md) also contain the minimal-edit question to carry into I2E planning and handoff.
