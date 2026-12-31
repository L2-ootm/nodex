# Nodex

When many people open the same website, each browser downloads the same data from the server. Nodex explores whether the next copy can come from another visitor's browser instead, and how that browser can know the copy is still current.

It is a working proof of concept, not a product.

## How it works

1. A Service Worker in each browser intercepts data requests and looks in its own encrypted cache.
2. If the data is missing or old, it asks other connected browsers over WebRTC.
3. If no browser has a current copy, it goes to the server as usual.
4. When data changes, the server gives the change a sequence number, and browsers pass that news to each other (gossip). Once a browser learns of a newer number, it stops using its old copy.

## What was measured

Ten browser nodes on one computer, in the controlled test of [Phase 6](Nodex_Phase6_Complete_Technical_Report.md):

| Measure | Result |
|---|---:|
| Requests answered by a cache or another browser | 99.01% (101 observations) |
| Time for a change to spread, median / 95th percentile | 2 ms / 6 ms |
| Runs in which every node received the change | 93.33% of 30 |

A later full run gave 98.02%, 7 ms / 9 ms and 90%.

## What is not proven yet

- Behavior across real networks: different homes, mobile data, strict firewalls or long distances.
- Mobile browsers and tabs in the background.
- A stable public demo: the hosted test has both passed and timed out.

The [status log](STATUS.md) has the full history, failures included, and the [test plan](Nodex_Multi_Machine_Test_Plan.md) says how to measure the rest.

## Try it

```bash
npm install
npm run demo        # ten-node demo, exports JSON and CSV metrics
npm test            # unit and browser tests
```

## Reports and research

- `NODEX_RESEARCH_RIGOR_STANDARD.md` — research rigor standard for paper-track development, evaluation, claims, collaboration, and real P2P evidence.
- `Nodex_Technical_Report.md` — main research report.
- `Nodex_Phase3_Complete_Technical_Report.md` — gossip/P2P/cache/encryption phase report.
- `Nodex_Phase4_Complete_Technical_Report.md` — volatility heuristic phase report.
- `Nodex_Phase5_Complete_Technical_Report.md` — 10-node metrics harness report.
- `Nodex_Phase6_Complete_Technical_Report.md` — integration hardening/demo report.
- `Nodex_Phase7_External_Validation_Report.md` — external-validity execution report.
- `Nodex_Multi_Machine_Test_Plan.md` — physical LAN/WAN/TURN/geographic validation plan.
- `research/` — formalization, benchmark, connectivity, consistency, and state-of-the-art research notes curated for public review.

Internal planning logs, private beta ledgers, person-specific test runbooks, meeting transcripts, and raw operational artifacts are intentionally excluded from the public repository.

## Code map

- `src/sw/sw.ts` — Service Worker fetch routing, freshness, decrypt, P2P bridge, demo hooks.
- `src/p2p/p2p-manager.ts` — page-side WebRTC connection manager.
- `src/gossip/gossip-engine.ts` — custom epidemic gossip engine.
- `src/server/mock-api.ts` — encrypted mock origin and gossip seed endpoint.
- `src/server/signaling-server.ts` — Hono WebSocket matchmaker with room-scoped peer registries.
- `src/server/beta-coordinator.ts` — separate Vercel/Hono beta API control plane for token auth, personalized tester invites, sessions, evidence, logs, token management, Blob-backed storage, and backend request simulations.
- `api/signal/[...path].ts` — Vercel-compatible HTTP signaling fallback for deployed WebRTC handshakes and room-scoped gossip seeds.
- `src/dashboard/dashboard.ts` — metrics dashboard and SW registration.
- `apps/beta-suite/` — Next.js tester/admin beta suite. The `/run` page embeds the real `/metrics.html` protocol runtime rather than a simulated checklist.
- `tests/phase-05.spec.ts` and `tests/phase-06.spec.ts` — 10-node validation/demo suites.
- `scripts/verify-deployed-p2p.ts` — remote production smoke that verifies hosted WebRTC edge formation and a real `peer-fetch`.

## All commands

```bash
npm run typecheck
npm run build
npm run beta:next:build
npm run test:unit
npm run test:beta-next
npm run verify:deployed-p2p
npm test
npm run demo
npm run validate:external
npm run stress:external
npm run beta:server
npm run beta:stack
npm run beta:export-ledger
npm run metrics:export
```

The deployed P2P smoke derives its expected deployment commit from the current Git `HEAD` and refuses to produce hosted evidence when either the browser runtime or API reports a missing or different commit. Override intentionally with `npm run verify:deployed-p2p -- --expected-commit=<sha>` or `NODEX_DEPLOYED_EXPECTED_COMMIT`.

Use `NEXT_PUBLIC_NODEX_BETA_API_URL` for the frontend API target. Never expose Supabase service-role/secret keys or beta admin tokens through `NEXT_PUBLIC_*`.
