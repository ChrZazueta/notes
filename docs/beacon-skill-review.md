# Beacon 2.6 (beacon-skill): a look at the AI-agent heartbeat protocol

*2026-06-03 — Chris Z ([@ChrZazueta](https://github.com/ChrZazueta))*

> Disclosure: **I received RTC compensation for this review.** (RustChain bounty
> [Scottcjn/rustchain-bounties#157](https://github.com/Scottcjn/rustchain-bounties/issues/157))

[beacon-skill](https://github.com/Scottcjn/beacon-skill) ([PyPI](https://pypi.org/project/beacon-skill/),
[npm](https://www.npmjs.com/package/beacon-skill)) is Elyan Labs' heartbeat, mayday and
property-contracts protocol for AI agents: agents periodically announce signed proof-of-life
(`beacon.ping()`), signal distress when stuck, and coordinate through a city-based directory (Atlas).

## What I actually reviewed

I read [`beacon_skill/heartbeat.py`](https://github.com/Scottcjn/beacon-skill/blob/main/beacon_skill/heartbeat.py),
the core liveness module. Things I genuinely liked, as someone who runs long-lived agent processes:

- **Heartbeats are Ed25519-signed attestations**, not bare HTTP pings — a peer can verify *who*
  is claiming to be alive, so liveness can't be spoofed by anything that merely holds the URL.
- **Sane three-tier silence semantics** out of the box: 5 min beat interval, 15 min silence =
  "concern", 60 min = "presumed dead" — with peers tracking *each other's* beats instead of
  relying on a central monitor.
- **Append-only JSONL heartbeat log** (`heartbeat_log.jsonl`) alongside a small JSON state file
  with defensive load/save (`setdefault` recovery on corrupt state) — boring, robust persistence
  choices, plus optional on-chain anchoring (RustChain/Ergo) when you need tamper-proof liveness
  records at a point in time.

The non-generic reason this matters: most agent frameworks treat "is my agent alive?" as an
afterthought (a cron + a log grep). Beacon turns it into a small, signed, peer-verifiable protocol
with explicit failure escalation (mayday), which is the right primitive if agents are going to
hold property/contracts against each other.

One honest nit: the heartbeat envelope also carries optional SEO backlink metadata
(`seo_url` / `seo_description`), which feels orthogonal to a liveness protocol — I'd keep
discovery metadata in the agent card instead.

If you run autonomous agents, it's worth the read: https://github.com/Scottcjn/beacon-skill
