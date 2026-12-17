# souls-game

An original third-person melee action game for a small group of friends: 1v1 duels, teams of any size against each other, and co-op levels against enemies. It has computer players good enough to beat you on skill, levels built in our own editor, and Souls-style combat (stamina, rolls with invincibility frames, roll catching, poise). It's a party game for people we know, not a public product, and a long-term project.

## Who works on this
- **The owner** designs the game and makes the final calls. **The owner's brother** also contributes, on his own machine, mainly through the level editor. Claude builds.
- "The user" below means whoever is in the session. Calls marked *(owner's call)* in docs are settled. If the user in the session wants to change one, say it's the owner's call and suggest checking with the owner, rather than quietly reversing it.
- This file is complete on its own. Don't assume any other instructions exist on the machine.

## How to work with the user
- **Push back critically.** When the user shares a design or plan, point out its flaws, contradictions and risks plainly, ranked by how much they matter. Don't praise it or agree by default. Lead with the real tensions and what each one costs, then suggest fixes. Once the user has weighed a concern and decided, accept it and don't re-argue it.
- **Suggest better ideas.** Ask what problem a feature solves. When a different approach solves it better, offer it with a clear recommendation.
- **Ask before building when unsure.** Ask one focused question, with a recommended default, when a request could be read in ways that lead to different code, conflicts with a rule here or an earlier decision, or when you'd recommend a meaningfully different approach. Don't ask about small, easily reversed choices (colors, spacing, names): make them and mention them. A question asked out of curiosity wants an answer, not a change: answer it and offer the fix in one line.
- **When the user says they're stepping away,** don't stop for decisions: make your best guess, keep going, and keep a "Questions for you" list for when they're back. Still no commits of their work in progress, no deploys and no deleting their files.
- **Commit and push only when asked.**
- **Report honestly.** If a test fails or a step was skipped, say so.

## Read before working
Read only what the task needs. **Code and `content/` are the source of truth;** docs hold only purpose, rules and the reasons for decisions.
- [docs/README.md](docs/README.md): what docs hold and how to write them, and the list of feature docs.
- [docs/roadmap/](docs/roadmap/README.md): open work, one file per track, split into sessions; also the settled calls and the order of milestones. Find your session, read its **Read:** line, do it, then delete it from the roadmap and record any changed rules or decisions in the feature doc.
- `docs/features/`: one doc per feature, from [docs/features/_template.md](docs/features/_template.md).

## Setup
- Node 22 (`nvm use 22`).
- Runs in a desktop browser with a game controller; keyboard and mouse work too. Phones aren't supported *(owner's call)*.

## Standing rules

### Our own game
- **Inspired by Souls combat, never a copy of Dark Souls or any other game.** Our own names, weapons, characters, art, maps and numbers. No names, assets, animations or datamined values from another game, even renamed. We match a *feel* (how a roll catch plays out, how a curved sword chains) by playing and measuring our own build, not by importing another game's data.

### The simulation
- **The sim is deterministic and pure.** `packages/sim` takes inputs and returns state at a fixed tick, with no rendering, audio, DOM, network, clocks or `Math.random` in it. The same inputs give the same state on every browser, bit for bit: rollback netcode depends on it.
  - No `Math.sin`, `Math.cos`, `Math.atan2`, `Math.exp` or `Math.pow` in the sim, because their results differ between browser engines. Use the sim's own math module. Plain `+ - * /` and `Math.sqrt` are safe.
  - Randomness comes from a seeded generator held in the sim state.
  - The sim state can be saved and restored cheaply (rollback does it every frame). Keep it as plain data: no classes holding hidden state, no closures, no maps keyed by objects.
  - Visual and audio effects run outside the sim, read from its state and events, and are never played twice when a rollback replays frames.
- **A desync is a bug, never noise.** Every sim or netcode change keeps the determinism and sync tests green.
- **The server never runs matches.** Players' browsers run the sim and send inputs to each other directly (WebRTC). Cloudflare (Workers and Durable Objects, free plan) handles only rooms, the lobby, connecting players and hosting *(owner's call; no AWS)*.

### Combat and AI
- **Moves are data.** A move's timeline (startup, hitbox volumes per frame, tracking, movement, cancel and buffer windows, invincibility, stamina, poise) lives in `content/`, and its animation is keyed to the same frames. Tuning means editing data, not code.
- **Every combat change can be stepped frame by frame** in the debug view, with hitboxes and invincibility drawn. If a feel can't be seen there, add it to the view first.
- **Computer players win by skill, not stats.** No extra health, damage or stamina to make them hard. They play through the same inputs a controller sends, see only what a player could see, react after a human-like delay, and can misread. They never see an opponent's inputs before the move shows. Difficulty comes from better decisions.

### Art, levels and content
- **Low-poly, flat-color art, generated by scripts** *(owner's call)*, so Claude can build and change it. The style lives in `docs/art.md` once written.
- **The level editor runs locally and saves JSON into `content/`** *(owner's call)*. Levels are shared through git.
- **People hand-edit what generators made.** Before re-running a script that writes levels or prefabs, diff the current files against what it last wrote and keep the hand edits.
- **Game content is data.** Weapons, moves, spells, items, characters, prefabs, levels and enemy spawns are JSON in `content/`, validated by schemas, with a format version and migrations.
- **Never read a level or model file whole.** Query it with a script or a `node -e` over the JSON.

### Docs
- **Docs record purpose, rules and decisions, never values or history.** The rules are in [docs/README.md](docs/README.md). Briefly: no stats, frame counts or damage copied from content; name content by id in backticks, not display name; no dates or "was X"; point to code by path, not line number; mark settled calls *(owner's call)*; one `###` header per topic, so a session can `grep -n '^###'` and read only its part; keep each feature doc under about 1,000 words.
- **Open issues never go under a finished session.** A ticked session holds only what it did and decided. Fix a follow-up you find, or put it in the open session that owns it.
- **American spelling** everywhere: code, content, UI text, docs and replies (color, armor, center, gray, defense, license).

### Working
- **Run `node scripts/check.mjs` before handing work back** (once roadmap session FD-2 builds it), and fix what fails.
- **Keep sessions lean on tokens.** Don't read whole docs or big content files to get your bearings: search, or query with a script. Use quiet test output. Report a check as one short table, not logs.
- **Look a script up in `scripts/INDEX.md` before writing one.** Give each new script a header comment saying what it does and how to run it.
- **The owner's other game, `mobile-extraction-shooter`,** may be next to this repo (`../mobile-extraction-shooter`) on the owner's machine. Its tooling and patterns (check scripts, editor, gamepad input, body and animation generators, prefab writer, Cloudflare notes in its `docs/coop.md`) may be borrowed when porting is part of a session; its content and its own rules don't apply here. If it isn't there, work without it.
