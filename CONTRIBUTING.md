# Maintaining the WoW: Forever reference

Ask in plain language. Name the mechanic and what you want to know. A screenshot, log excerpt or hotfix link helps if you have one. A question alone can start a review.

| Request | Where to start |
| --- | --- |
| Research a missing rule | Search the [manual](README.md), tables and dated evidence for existing coverage. |
| Expand an entry | Identify the missing condition, rank, example or interaction. |
| Challenge a value | Compare the reported result with the existing formula and its source under the same conditions. |
| Update after a change | Identify the affected build and check which rules and exceptions changed. |

## Review the evidence

Read the entry, data and sources at one revision. Check build, level, talents, target, rank, rounding and PvE or PvP context as relevant. Compare independent Forever evidence where available. Keep observations separate from simulator predictions and other editions.

Report what holds up, what differs and what remains uncertain. If the existing entry still answers the question, stop there. If credible sources disagree, record both with their limits and mark the claim disputed. Use the [evidence classifications](README.md#supporting-research) before changing a value.

## Make a focused change

1. Give each rule one primary topic. Link related topics to it. Put class exceptions under Class-Specific Mechanics. Leave gameplay recommendations and addon decision logic in their own projects.
2. Update the explanation, affected data and worked example together where applicable. Record units, source, observation date, review date and build if known. Preserve dated snapshots and source IDs. Note which older finding a new rule supersedes.
3. Open a PR against `main` with the evidence, affected calculations and any uncertainty. Check the results below and get review before merging.

Use an issue only if work needs to continue later. Start its title with `research`, `challenge` or `update` and include the open question and next check. Use `research` for expansions.

## Verify the change

The [workflow](.github/workflows/validate-shared-mechanics.yml) runs [Check shared mechanics](data/mechanics/check.py) on relevant PRs. With local execution authorized, run `python3 -I data/mechanics/check.py` from the repository root. The check needs Python 3 and this checkout only.

It checks selected calculations and evidence references in attributes, combat and spells. Review changed links and examples separately. For Rogue changes, check [rank sources](data/mechanics/rogue.json) and compare Shank and Hemorrhage with [combat data](data/mechanics/combat.json). The validator does not read the separate Rogue table, visit websites or replay combat logs.
