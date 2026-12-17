# Netcode

Rollback: each player's own inputs act at once, the other players' inputs are predicted, and when real inputs arrive the sim rewinds and replays. Every peer runs the same sim and must agree bit for bit.

- [ ] **NC-1. Rollback core.**
  - A snapshot ring buffer, prediction (repeat the last input), rewind and resimulate, confirmed frames. Two peers in one process over a fake link with latency, jitter and loss.
  - Done when: a test duel over a bad fake link ends with matching hashes on both peers.
- [ ] **NC-2. Sync test mode.**
  - Every frame, roll back a set number of frames and resimulate, comparing hashes; runs in the test suite on recorded matches. It catches nondeterminism before it ever reaches a real match.
  - Done when: a planted nondeterminism fails the test with the frame and the part of the state that differs.
- [ ] **NC-3. Transport.**
  - WebRTC data channels, unordered and unreliable, connected through the room's signaling (PS-2). Each packet carries the last several input frames and an ack, so a lost packet costs nothing.
  - Done when: two browser tabs duel over WebRTC on one machine.
- [ ] **NC-4. Time sync and desync detection.**
  - Keep peers' frames in step (the one ahead waits a little), adaptive input delay, a hash exchange every so often, and on a desync both peers save a dump to diff.
  - Done when: a dump from a planted desync names the differing field.
- [ ] **NC-5. Rendering under rollback.**
  - Effects and sounds come from sim events, played once and corrected or canceled when a rollback changes them; the remote character's corrections are smoothed without moving the hitboxes.
  - Done when: a rollback-heavy replay plays no duplicate sounds or effects.
- [ ] **NC-6. Network lab and the first real match.**
  - A client panel to add latency and loss, rollback stats on screen, and a duel over the real internet with a friend.
  - Done when: the owner plays a friend; the stats are recorded in the netcode doc as rules for budgets.
- [ ] **NC-7. Performance budget.**
  - A Node bench of the sim's cost per frame times the worst rollback, with a budget that fails the check.
  - Done when: the check fails when the budget is broken.
- [ ] **NC-8. Relay fallback.** When players can't connect directly: Cloudflare's TURN if it fits the free plan, otherwise a relay through the room's Durable Object.
- [ ] **NC-9. Up to four players.** A mesh of peers for 2v2 and co-op; a player dropping mid-match.
- [ ] **NC-10. Joining a co-op level in progress.** Sending the full state to a joining peer.
