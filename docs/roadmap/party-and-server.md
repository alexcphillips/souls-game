# Party and server

A small Cloudflare Worker on the free plan: rooms with codes, the lobby, connecting players to each other, and hosting the client. The server never runs the match; peers do.

- [ ] **PS-1. Worker and room scaffold.**
  - Wrangler, one Durable Object per room, create and join by code, WebSocket hibernation so an idle room costs nothing, lobby state (players, teams, ready). Borrow from the shooter's party code where it fits.
  - Done when: two browser tabs join one room under `wrangler dev`; tests cover full rooms and bad codes.
- [ ] **PS-2. Signaling.** The room passes WebRTC offers, answers and candidates between peers.
- [ ] **PS-3. Lobby screen.** Controller-driven (port the shooter's pad navigation): mode, level, teams, loadout, ready.
- [ ] **PS-4. Match start.** Peers agree on seed, level, content hash and build version, and refuse to start on a mismatch.
- [ ] **PS-5. Deploy.** The client as static assets on Cloudflare plus the Worker, one deploy script, a version check that tells an outdated client to reload.
- [ ] **PS-6. Local profiles.** Characters and loadouts saved in the browser, with export and import.
