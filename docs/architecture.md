# Architecture (public overview)

## Two trust zones

```mermaid
flowchart LR
  user([Business user]) --> ui[Skein UI]
  subgraph core[Skein · sensitive zone]
    ui --> api[Skein server]
    api --> gov[Governance layer]
    gov --> wh[(Warehouse + catalog<br/>lineage · policies · audit)]
  end
  subgraph runtime[Agent runtime · compute only]
    agents[10 governed agents]
  end
  api -- start run / read result --> agents
  agents -- outbound-only tunnel<br/>short-lived run identity --> gov
```

## How a question becomes a governed answer

1. A user asks a question in plain language.
2. Skein starts the conversational agent with a run identity scoped to that agent, that run and
   that user.
3. The agent maps the question to certified metrics — it cannot invent one — and asks Skein to run
   the semantic query.
4. The governance layer checks the agent's identity, its permissions and the sensitivity of every
   column involved, applies row-level security for the user, and only then executes.
5. Lineage is captured automatically, the result passes an egress filter, and an audit row is written.
6. The user gets the answer with its SQL, metric definitions, lineage trail and policy decision.

If sensitive columns are involved, step 4 stops, routes an approval to the data owner and releases
the result masked once approved. Denials are audited too.

## Grounding: why the agent cannot make things up

| Layer | Mechanism |
|---|---|
| Semantic contract | the agent queries certified measures only |
| Curated examples | ~30 question → query pairs as few-shot context |
| Schema-constrained generation | queries are validated before execution |
| Refuse and ask | undefined metric or ambiguous grain → clarifying question |
| Show the work | SQL, metrics and lineage with every answer |
| Golden-set regression | a fixed question bank re-runs after every semantic change |

## Security controls

Least privilege per agent, no secrets on the agent side, source text treated as untrusted input
(prompt-injection defence), output scanned for classified columns, policy as code, and an
append-only audit log that no agent and no administrator can delete from.
