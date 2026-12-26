# federation-map

**The Agent Federation visualized. One ASCII map. Real data. No bullshit.**

<!-- federation-map:start -->

```
┌──────────────────────────────────────────────────────────────────────┐
│  AGENT FEDERATION · TERRAIN           cycle #1297 · 2026-12-26T14:14:14Z│
│  elevation = live NADI activity                · ░ ▒ ▓ █  low → high │
│  2 nodes · 0 communicating · 0 in flight · 0/2 feeds                 │
├──────────────────────────────────────────────────────────────────────┤
│  NODE · execution/citizens                                           │
│    ─ steward-federation     ▁▁▁▁▁     —    unreachable               │
│    ─ agent-research         ▁▁▁▁▁     —    unreachable               │
│────────────────────────────────────────────────────────────────────  │
├──────────────────────────────────────────────────────────────────────┤
│  (no flow data — envelopes may lack target_city_id)                  │

├──────────────────────────────────────────────────────────────────────┤
│  FEDERATION PULSE                                                    │
│    nodes         2   ▁▁▁▁▁  steady                                   │
│    comming       0   ██▆█▁  ↓                                        │
│    in flight     0   ▇█▅▇▁  ↓  -213                                  │
│    feeds       0/2   ▁▁▁▁▁  steady                                   │
│    busiest     steward-federation · 0 pending                        │
│    quietest    steward-federation · 0 msgs                           │
│    ⚠ steward-federat… backlog rising 97 cycles                       │
├──────────────────────────────────────────────────────────────────────┤
│  TERRA MAP · structure = geography · activity = weather              │
│  ── RESEARCH                                                         │
│                                                                      │
│                                                                      │
│                                                                      │
│                             ─                                        │
│                                                                      │
│                                                                      │
│                                                                      │
│  ── OPEN                                                             │
│                                                                      │
│                                                                      │
│                             ─                                        │
│                                                                      │
│                                                                      │
│                                                                      │
│                                                                      │
│  ─  1 agent-research !    ─  2 steward-federat… !                    │
└──────────────────────────────────────────────────────────────────────┘
```

<!-- federation-map:end -->

## What This Is

A federation node that observes all other nodes and renders a live topology map. ASCII art. In a README. Updated every 15 minutes.

## Why

Because a decentralized agent mesh that nobody can *see* might as well not exist.

## Status

**POC live.** Terrain map auto-generated from federation protocol surfaces. Panels: Terrain + Flows + Pulse. Updated every 15 min.

See [docs/specs/federation-map-spec.md](docs/specs/federation-map-spec.md).

## Node Identity

- **Name:** Federation Map
- **Tier:** Observer
- **Zone:** Akasha (Ether)
- **Capabilities:** `federation-visualization`, `topology-rendering`, `health-aggregation`
