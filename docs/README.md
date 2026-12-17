# Docs: what we write and how

Docs hold what the code and content can't tell you: **what a feature is for, the rules it must keep, and why we chose it.** Anything that can be read from `content/` or the code is left out, so it can't go stale.

## Where each kind of fact lives

| Fact | Lives in | Not in docs |
|---|---|---|
| Names, stats, frame data, damage, costs | `content/` JSON | never copied into docs |
| How a system works in detail | the code and its tests | point to the file instead |
| Values you want to see as a table | a script that reads content | generate it, don't write it |
| History | `git log` | no dates, no "was X" |
| Open work | [roadmap/](roadmap/README.md) | finished sessions are deleted |
| Purpose, rules, decisions and their reasons | `docs/features/<feature>.md` | — |

## Writing rules for feature docs

1. **One feature per file**, from [features/_template.md](features/_template.md), under about 1,000 words. Split it if it grows past that.
2. **No values from content or code.** One exception: when the number *is* the decision ("at most four players in a match"). Then name the file or constant that holds it.
3. **Refer to content by id, in backticks**, never by display name.
4. **No history.** State the decision as it stands now.
5. **Mark settled calls** with *(user's call)*, with the reason when it isn't obvious.
6. **Point to code by file path**, never by line number.
7. **Update the doc in the same session that changes a feature's purpose or rules.** Tuning and new content don't touch docs.
8. **One `###` header per topic**, so a session finds its part with `grep -n '^###'` and reads only that range.

## Features

A feature doc is written by the session that builds the feature. Status: ☐ not written · ◐ started · ☑ written.

- ☐ **sim-core**: fixed tick, determinism, math, state snapshots
- ☐ **combat**: actions, stamina, rolls, move timelines, hits, poise, guard, parry
- ☐ **characters-and-animation**: skeleton, bodies, clips, weapon models, art style
- ☐ **netcode**: rollback, transport, sync, desyncs
- ☐ **party-and-server**: rooms, lobby, signaling, deploy
- ☐ **ai**: perception, duel bots, team helpers, enemies
- ☐ **editor-and-levels**: level format, editor, prefabs, checks
- ☐ **modes**: duels, teams, co-op levels
- ☐ **items-and-magic**: equipment, inventory, consumables, spells
