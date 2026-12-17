# AI

Computer players that win by skill, never by stats. They play through the same input frame as a person, inside the sim (so every peer agrees), see only what a player could see, and react after a human-like delay.

- [ ] **AI-1. Bot interface and perception.**
  - A bot writes the same input frame a pad does. Its view of the world is built from what's visible and passed through a reaction delay; it never sees an opponent's inputs.
  - Done when: a test proves a bot can't respond to an attack before its delay; the bot is deterministic under rollback (NC-2's sync test passes with bots).
- [ ] **AI-2. Duel bot v0.** Spacing, approach, attacking, rolling away from attacks it sees start.
- [ ] **AI-3. Reading frame data.** Knows the timelines of moves it sees (as a practiced player does): punishes recovery, rolls on the right frame, catches rolls.
- [ ] **AI-4. Learning the opponent.** Within a match, notices habits (roll direction, panic rolls, rolling into attacks, greedy chains) and exploits them, with seeded imperfection.
- [ ] **AI-5. Headless arena runner.**
  - Bot against bot, many seeded matches in Node, one table: win rate, roll-catch rate, trades, damage per stamina. How AI changes are judged.
  - Done when: `--compare <git ref>` prints before and after.
- [ ] **AI-6. Difficulty and personalities.** Reaction time, read accuracy and aggression as the dials; a few named styles. The owner plays each.
- [ ] **AI-7. Team helpers.** Bots in x vs y: picking targets, not ganging up unfairly, covering a teammate.
- [ ] **AI-8. Co-op enemies.** Cheaper enemy brains for levels: patrol, notice, chase, leash, attack patterns per enemy type, kept within the frame budget.
- [ ] **AI-9. Self-play tuning.** Searching a bot's dials with the headless runner for the strongest settings, then capping them per difficulty.
