# Maintaining the WoW: Forever mechanics reference

Start with [the manual](README.md). Keep this repository focused on what the game does. Put class builds, gear recommendations, progression advice and publishing decisions in their respective guides.

## Before editing

1. Read the applicable [mechanics notes](data/mechanics/README.md), table and cited research at the same commit. Identify the client build, class, level, spell rank, target type and PvE or PvP context that affect the claim.
2. Prefer evidence specific to WoW: Forever. Distinguish measured results, client values, simulator predictions and examples. Another edition alone cannot establish Forever behavior.
3. Check existing records before adding a fact. Shank and Hemorrhage appear in both [combat](data/mechanics/combat.json) and [Rogue](data/mechanics/rogue.json) data. Compare them when either changes.

## Recording and checking changes

- Preserve dated research snapshots and source identifiers. Record new evidence separately with its source, observation date, build when known, scope and limitations. Distinguish the date of review from the date of observation.
- State units and conditions beside formulas. Keep provisional and disputed results out of confirmed calculations. Preserve historical exceptions with their build and leave unsupported values unknown.
- For rule changes, update the relevant explanation and regression example together. Review the evidence before changing an expected value or classification in the validator.
- Use a pull request against `main`. Check the **Check shared mechanics** job and report what passed, failed or remains unverified. When local execution is authorized, the equivalent command is `python3 -I data/mechanics/check.py`. Review Markdown links and Rogue rank changes separately.
- Keep validation offline and self-contained. Do not fetch a guide checkout, install a simulator or publish changes to another project as part of maintenance.
