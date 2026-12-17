# Combat

Souls-style melee in our own sim: movement, lock-on, stamina, rolls, move timelines, hits, poise, guard and parry. The bar is roll catching that feels earned: whether a roll is caught comes from timing, spacing and the weapon's sweep, readable in the debug view.

- [ ] **CB-1. Character controller.**
  - Capsule against static level shapes (boxes, ramps, stairs), gravity, step-up, slopes, no sliding through walls at any speed. Movement relative to the camera yaw in the input frame.
  - Done when: tests cover walls, corners, steps and ramps; a replay crosses a test course.
- [ ] **CB-2. Lock-on and camera.**
  - Lock-on target chosen in the sim (deterministic), switch with a stick flick, strafe while locked, break on distance or line of sight. Camera follow in the client only.
  - Done when: locked movement circles a dummy cleanly; switching picks the target the stick points at.
- [ ] **CB-3. Actions, stamina and buffering.**
  - The action state machine: an action's frames, when the next input is buffered, when it can cancel into what. Stamina costs, the regen delay, acting at low stamina.
  - Done when: tests pin buffer and cancel rules; the debug view shows the buffered input.
- [ ] **CB-4. Roll and backstep.**
  - Roll in eight directions while locked (any direction unlocked): invincibility window, a speed curve, distance, recovery, stamina cost; backstep. All values in content.
  - Done when: the debug view shows invincible frames; a test pins distance and duration from content.
- [ ] **CB-5. Move timelines.**
  - The move format: hitbox capsules per frame (swept between frames so fast swings can't skip a target), tracking strength and when it locks, root motion, stamina and poise cost, cancel and buffer windows. Schema, loader, debug drawing of the sweep.
  - Done when: a test move hits a target it passes through at any frame rate; a move file that breaks the schema fails the check.
- [ ] **CB-6. Hits, damage and poise.**
  - Hitbox against hurtboxes, at most one hit per target per swing, hitstop, damage, poise damage and staggers, trades resolved in a fixed order so peers agree. Health and stamina bars.
  - Done when: tests cover trades, double hits and poise breaks.
- [ ] **CB-7. The roll-catch lab.**
  - A training dummy scripted to roll at chosen frames, in chosen directions, from chosen ranges; the lab plays every combination against a move and prints a table of caught and dodged.
  - Done when: the table for a test move matches what the debug view shows frame by frame.
- [ ] **CB-8. The first curved sword. (design)**
  - Our own curved sword: light chain, heavy, running attack, roll attack, backstep attack, with animations (CH-5). Tuned with the owner until it feels right, using the lab tables and play.
  - Done when: the owner signs off on the feel; milestone 1 is met.
- [ ] **CB-9. Guard and guard break.** Shields and weapon guards, stamina damage on block, guard break into a stagger.
- [ ] **CB-10. Parry and riposte.** Parry window, what can be parried, riposte damage and its invincibility.
- [ ] **CB-11. Backstabs.** When a hit from behind becomes a critical, and how to avoid giving one.
- [ ] **CB-12. A second weapon archetype.** A straight sword or a greatsword, to prove the move format fits more than one weapon.
- [ ] **CB-13. Healing.** A limited healing item, its drink animation and when it can be punished.
