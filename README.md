# WoW: Forever mechanics reference

Use this manual to understand how World of Warcraft: Forever handles stats, combat and abilities. Guides and addons can use the same evidence and tables to make their own recommendations.

[Character Attributes](#character-attributes) · [Combat Ratings](#combat-ratings) · [Physical Combat](#physical-combat) · [Spell Mechanics](#spell-mechanics) · [Class-Specific Mechanics](#class-specific-mechanics) · [Supporting Research](#supporting-research)

## Character Attributes

Start with the [attribute calculations](data/mechanics/README.md#comparing-two-items) for Strength, Agility, Stamina and Intellect. Select the class and level in the [conversion tables](data/mechanics/attributes.json) using index `level - 1`.

For example, 8 Agility gives a Rogue about 0.615 percentage points of physical crit at level 30 (8 ÷ 13) and 0.276 at level 60 (8 ÷ 29). Add the effect of [crit rating](#combat-ratings) separately.

## Combat Ratings

Use the [rating conversions](data/mechanics/attributes.json) to translate rating into percentage points. Check the [level and target assumptions](data/mechanics/README.md#combat-assumptions-and-exceptions) before applying hit, crit, haste or expertise. A hit target depends on the attack and opponent. Spell Piercing concerns resistance, which can still affect a landed spell.

## Physical Combat

[Attack power and weapon comparisons](data/mechanics/README.md#comparing-two-items) describe how stats affect an attack. The [combat tables](data/mechanics/combat.json) and [worked examples](data/mechanics/README.md#combat-assumptions-and-exceptions) cover single attacks, dual wielding, glancing blows, avoidance and mitigation. Keep ordinary special attacks separate from auto-attacks.

## Spell Mechanics

Use the [spell records](data/mechanics/spells.json) and [damage calculations](data/mechanics/README.md#spell-damage-and-area-effects) to identify the rank, effect and unit of damage. A coefficient may apply to one hit, one tick or one marked target.

For Blizzard ranks 1 and 6, a tick with 40 recorded hits deals half the uncapped damage per enemy (20 ÷ 40). The same reduction for Arcane Explosion and Consecration is a prediction. The [area study](research/mechanics/aoe-spell-scaling-2026-12-29.md) saw Arcane Explosion reach 11 enemies. That was the largest sample, not a target limit.

## Class-Specific Mechanics

Start with the general rule above, then check the class, form, talent or ability for exceptions.

- **Druid** — See Cat Form in the [class tables](data/mechanics/attributes.json) before calculating attack power.
- **Mage and Paladin** — See the [spell records](data/mechanics/spells.json) for Arcane Blast, Champion of the Light and Judgements.
- **Rogue** — See the [ability notes](data/mechanics/rogue.md) and [rank data](data/mechanics/rogue.json) for combo points, weapon effects, bleeds and poisons. The PvP examples illustrate specific situations.

## Supporting Research

**Verified-live** applies to the cited build and sample. **Corroborated** values have supporting evidence within their stated scope. **Provisional** claims need confirmation. **Disputed** claims have conflicting evidence. **Unknown** means evidence is missing. A null may also mean a rule does not apply. Never assume it means zero.

- [December 13 stats notes](research/mechanics/primary-stats-2026-12-13.txt) and [December 28 revision](research/mechanics/primary-stats-2026-12-28.txt) preserve the original work on attributes and gearing.
- Trace spell source IDs beginning with S to the [spell evidence](research/mechanics/spell-mechanics-2026-12-29.md#source-records-and-confidence) and A to the [area evidence](research/mechanics/aoe-spell-scaling-2026-12-29.md#source-records-and-confidence).

Dated notes preserve the review status at the time of writing. The area study still says “Pending shared library audit.” Its reviewed findings are now in [spells.json](data/mechanics/spells.json). Use `inputs` within scope, check `observations` for sample limits and exclude `researchOnly` from confirmed calculations.

### Checking a revision

Read the tables and sources at the same commit. The [original snapshot](https://github.com/sumatkn/wow-forever-mechanics/tree/39c1a0d1aafe70171d3340193dcd8567bd818e48) preserves the imported files.

See [how to research, expand, challenge or update a mechanic](CONTRIBUTING.md) for evidence review and validation.
