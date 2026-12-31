# WoW: Forever mechanics reference

A field manual for how World of Warcraft: Forever handles character stats, combat and spells. Each rule applies to the levels, builds, targets and effects covered by its evidence. Start with the question closest to yours.

| Question | Read | Data |
| --- | --- | --- |
| What changes when I gain a stat? | [Attributes and item comparisons](data/mechanics/README.md#comparing-two-items) | [Class and level tables](data/mechanics/attributes.json) |
| How do hit, avoidance and resistance interact? | [Combat rules and exceptions](data/mechanics/README.md#combat-assumptions-and-exceptions) | [Combat tables](data/mechanics/combat.json) |
| How much damage does spell power add per hit, tick or target? | [Spell damage and area effects](data/mechanics/README.md#spell-damage-and-area-effects) | [Spell records](data/mechanics/spells.json) |
| How do Rogue abilities, bleeds and poisons work? | [Rogue notes](data/mechanics/rogue.md) | [Ability ranks and sources](data/mechanics/rogue.json) |

## Two examples

**Does 8 Agility always give the same physical crit chance?** For a Rogue, the gain is about 0.615 percentage points at level 30 (8 ÷ 13) and 0.276 at level 60 (8 ÷ 29). The [level table](data/mechanics/attributes.json) uses index `level - 1`. These are changes in chance, not relative increases in damage.

**Does every area spell scale the same way?** At 40 enemies, the [Blizzard study](research/mechanics/aoe-spell-scaling-2026-12-29.md) supports multiplying the whole tick by 20 ÷ 40 for each enemy. The same reduction for Arcane Explosion and Consecration is a prediction. The study saw Arcane Explosion reach only 11 enemies. That number describes the sample, not a target limit.

## How to read the evidence

- **Verified-live** describes observations within the cited build and sample. Check whether the same rank, talent, target and game mode apply.
- **Corroborated** means the sources support a working value within a stated scope. A later hotfix can supersede it.
- **Provisional** values need confirmation. **Disputed** values have competing evidence. **Unknown** means the evidence is missing. A null entry may also mean the rule does not apply. Never substitute zero for a missing value.

For spells, start with `inputs`, read `observations` for the tested conditions, and keep `researchOnly` out of confirmed calculations. Trace S identifiers to the [spell source records](research/mechanics/spell-mechanics-2026-12-29.md) and A identifiers to the [area source records](research/mechanics/aoe-spell-scaling-2026-12-29.md). The [December 13](research/mechanics/primary-stats-2026-12-13.txt) and [December 28](research/mechanics/primary-stats-2026-12-28.txt) stats notes preserve the original research. Older examples and PvP advice in the Rogue notes are context, not universal rules.

## Checking a revision

Read the tables and evidence at the same commit. The [original snapshot](https://github.com/sumatkn/wow-forever-mechanics/tree/39c1a0d1aafe70171d3340193dcd8567bd818e48) preserves the imported files.

The [GitHub Actions workflow](.github/workflows/validate-shared-mechanics.yml) runs the [offline validator](data/mechanics/check.py) on relevant pull requests to `main`. It checks selected calculations, cross-references and evidence classifications in the attributes, combat and spell tables against local records. It does not check the separate Rogue rank table, replay combat logs, verify live websites or detect new hotfixes.

For an authorized local check, run `python3 -I data/mechanics/check.py` from the repository root with Python 3. No packages, game installation or guide checkout are required. See [maintenance instructions](AGENTS.md) for changes.
