# Foundation

The repo, tools, deterministic sim core, input and debug view every other track builds on.

- [ ] **FD-1. Repo scaffold.**
  - npm workspaces: `packages/sim` (pure, no DOM), `packages/client` (Vite, three.js, React for menus and editor panels), `packages/server` (Worker). Strict TypeScript, ESLint, Prettier, Vitest with the module cache off per package. Node 22.
  - Done when: `npm test` and the typecheck pass; the dev server shows a three.js scene with a floor and a capsule.
- [ ] **FD-2. The check script and its gates.**
  - Port from the shooter (`scripts/check.mjs`, `docs-check.mjs`, `index.mjs`, `heavy-slot.mjs`, `american-spelling.mjs`), trimmed to this repo: typecheck, quiet tests, docs check, spelling, script index. `heavy-slot` keeps working when the shooter isn't on the machine.
  - Done when: `node scripts/check.mjs` prints one table and passes; `scripts/INDEX.md` exists.
- [ ] **FD-3. Content pipeline.**
  - `content/` JSON with schemas, a format version per file and a migration path; a loader the sim can use without the DOM or file system; a content hash so peers refuse to play on different content.
  - Done when: a bad file fails the check with a clear message; a test migrates an old-version file.
- [ ] **FD-4. Deterministic core.**
  - The sim's math module (vectors, quaternions, our own sin, cos, atan2), a seeded RNG in the state, a fixed 60 Hz step with render interpolation, a state hash, and snapshot and restore of the whole state.
  - Done when: a scripted match gives the same hash in Node, Chromium, Firefox and WebKit (Playwright); a test fails if the sim imports `Math.sin` and the like.
  - Read: CLAUDE.md → The simulation.
- [ ] **FD-5. Input.**
  - Port the shooter's gamepad layer (`packages/client/src/input`: pad driver, labels, rumble), with keyboard and mouse as a fallback. Build the sim's input frame: buttons as bits, sticks and camera yaw as small integers. This frame is exactly what netcode sends.
  - Done when: a test round-trips an input frame through its byte encoding; a pad test page shows every button.
- [ ] **FD-6. Debug view and replays.**
  - Pause, step forward one frame, slow motion; draw capsules, hurtboxes, live hitboxes, invincibility and the current action and frame; record a session's inputs to a file and replay it to the same hash.
  - Done when: a recorded replay reproduces the run exactly; every overlay can be toggled from the pad.
