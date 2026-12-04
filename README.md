# The Bug Dealers · Aetherion D&A

**Source system to insight, run by agents — and the agents are governed.**

Enterprises can't get value from their data fast enough, and leaders won't let AI near sensitive
data because they can't see what it does. Aetherion D&A answers both: agents run the whole data and
analytics lifecycle, from an Oracle ERP schema to a governed answer, and every agent is treated as
a user with its own permissions, checked, traced and audited on every action.

> We govern the agents, not just the data.

Built in two days at the Calfus Hackathon 2026 by team **The Bug Dealers**.

## What it does

```mermaid
flowchart LR
  src[(Oracle EBS<br/>Order-to-Cash)] --> s1[01 Connect<br/>& profile]
  s1 --> s2[02 Propose<br/>metrics]
  s2 --> g1{{Human gate}}
  g1 --> s3[03 Medallion<br/>bronze → silver]
  s3 --> s4[04 Gold STAR<br/>model]
  s4 --> g2{{Human gate}}
  g2 --> s5[05 Semantic<br/>layer]
  s5 --> s6[06 Grounded<br/>agent]
  s6 --> s7[07 Chat +<br/>dashboards]
  gov[[Governance spine: catalog · column lineage · classification · row-level security · immutable audit]]
```

- **Seven stages, ten agents, two human gates.** Agents do the work; people make the judgement calls.
- **Answers you can check.** Every answer ships with its SQL, the certified metrics it used and a
  lineage trail back to the source column.
- **Sensitive data stops and asks.** A request for PII or confidential columns is blocked, routed
  to the data owner, and released masked only after approval.
- **The agents never touch the data directly.** A governance layer sits between every agent and
  the warehouse: identity, permission, sensitivity scan, lineage — then, maybe, a query.

## How it is built

The system is split into two trust zones:

| Zone | Holds | Does |
|---|---|---|
| **Skein** (our core) | source data, warehouse layers, catalog, lineage, policies, approvals, audit | executes every query and every build step, decides what each agent may see |
| **Agent runtime** | agent code and prompts only | plans, proposes and explains; no data, no credentials, no direct database access |

Agents reach Skein only through an outbound-only private tunnel, with a short-lived identity per
run. Skein starts agent runs and reads their results; agents write proposals back, and Skein runs
them after the right human gate. More: [docs/architecture.md](docs/architecture.md).

## The agent crew

| Agent | Role | May touch |
|---|---|---|
| agtOrchestrator | plans the run, sequences the crew | metadata only |
| agtDiscovery | introspects and profiles the source, infers keys, classifies columns | source metadata (read-only) |
| agtMetric | maps cryptic ERP tables to business KPIs | catalog only |
| agtIngest | designs the bronze landing layer | bronze spec |
| agtTransform | cleanses, conforms, dedupes, SCD | silver spec |
| agtModel | designs the gold STAR model | gold spec |
| agtSemantic | certifies measures, joins, synonyms | semantic spec |
| agtGovern | proposes classification and policy changes | most audited |
| agtQuality | data-quality tests and reconciliation | aggregates only |
| agtChat | answers questions from certified metrics | semantic layer only |

No agent can grant itself permission. Policy changes are proposed by an agent and approved by a person.

## Demo

Four acts, under four minutes: an unreadable ERP schema, agents building the platform under human
approval, governance stopping a sensitive request, and one number traced back to its source column.

Screenshots and the demo video will be added to [`media/`](media/) after the final rehearsal.

## Honest scope

All data is synthetic. Production-grade hardening, multi-source ingestion, CDC at scale and a real
cloud warehouse are architecture claims, not part of this build.

## Team

The Bug Dealers · Calfus Hackathon 2026.
