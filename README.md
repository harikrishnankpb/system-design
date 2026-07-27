# 🗺️ System Design — Visual Study Notes

Simple, visual study notes covering the full [roadmap.sh/system-design](https://roadmap.sh/system-design) path.
Every topic is a self-contained HTML page with diagrams, plain-English explanations, curated YouTube links, and a spaced-repetition memory card.

**▶ Start here:** open [`index.html`](index.html) — an interactive roadmap. Click any node to open its note.

## What's inside

38 notes across 14 sections + a bonus group:

| # | Section |
|---|---------|
| 0 | Introduction |
| 1 | Fundamentals (Performance vs Scalability, Latency vs Throughput, CAP, Consistency & Availability patterns) |
| 2 | Background Jobs |
| 3 | Networking & Communication (DNS, CDN, TCP/UDP/REST/gRPC/GraphQL) |
| 4 | Traffic & App Layer (Load Balancers, Application Layer) |
| 5 | Databases (RDBMS, Replication, Sharding, Federation, Denormalization, SQL Tuning, NoSQL, SQL vs NoSQL) |
| 6 | Caching |
| 7 | Asynchronism (Message Queues, Task Queues, Back Pressure) |
| 8 | Idempotent Operations |
| 9 | Performance Antipatterns |
| 10 | Monitoring |
| 11 | Design & Implementation Patterns |
| 12 | Cloud Design Patterns (Data Management, Messaging) |
| 13 | Reliability Patterns (Availability/HA, Resiliency, Security) |
| ★ | Extras — IP, OSI Model, Consistent Hashing, Rate Limiting |

## Features

- **Simple English** — short sentences, plain words.
- **Diagrams everywhere** — inline SVG (CAP network-split, circuit-breaker state machine, hash ring, TCP handshake, and more).
- **Make it stick** — each note ends with self-test questions, a mnemonic, and a Day 1/3/7/14/30 review schedule.
- **Self-contained** — no build step, no external CSS/JS/fonts. Just open the HTML.

## Run locally

No tooling needed — just open `index.html` in a browser. To serve it over HTTP:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Hosting (GitHub Pages)

This repo is ready for GitHub Pages (it includes a `.nojekyll` file). Push it to GitHub, then in
**Settings → Pages** set the source to your default branch (root). Your site appears at
`https://<username>.github.io/<repo>/`.

---

*Path based on roadmap.sh/system-design. Notes are for personal study.*
