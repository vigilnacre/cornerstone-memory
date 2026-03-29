# cornerstone-memory

> Dual-format persistent memory architecture for AI agents.

Built at [Nacre Technology](https://nacretechnology.com.au) — extracted from the Vigil AI system.

---

## What is this?

`cornerstone-memory` is a production-tested memory layer for long-running AI agents. It solves a hard problem: **how do you give an AI agent memory that survives across sessions, scales to thousands of facts, and retrieves the right information at the right time?**

The answer is dual-format cornerstones — each memory node stores both a **narrative description** (for semantic retrieval) and a **structured JSON face** (for precise querying). Every node has a stable `entity_id` that enables supersession: updating a node never creates duplicates.

---

## Core Concepts

### Dual-Format Nodes

Each cornerstone has two faces:

- **Markdown narrative** — embedded into a vector database for semantic similarity search
- **JSON fields** — stored as structured metadata for exact queries and aggregations

```python
save_cornerstone(
    entity_id="sarah_griffin",
    markdown="Sarah Griffin is Jack's partner and company secretary at Nacre Technology.",
    json_fields={"name": "Sarah Griffin", "role": "Company Secretary", "email": "sarahegriffin98@gmail.com"},
    domain="business",
    entity_type="person",
    priority="critical"
)
```

### Supersession

Nodes with the same `entity_id` supersede each other — no duplicates accumulate across sessions:

```python
save_cornerstone(entity_id="server_status", markdown="Server is down", ...)
# Later:
save_cornerstone(entity_id="server_status", markdown="Server is back up", ...)
# Result: one node, updated — not two
```

### Semantic Retrieval

```python
results = search_cornerstones(query="contact details for company secretary")
# Returns: sarah_griffin node, ranked by cosine similarity
```

### Structured Queries

```python
total = search_cornerstones(
    query="total AUD expenses",
    operation="sum",
    field="total_aud",
    domain="business"
)
```

---

## Architecture

```
Agent Prompt
     │
     ▼
┌─────────────────────────────────┐
│     Cornerstone Retrieval       │
│  semantic search → top-k nodes  │
│  structured query → aggregates  │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│         Qdrant VDB              │
│  narrative embeddings (dense)   │
│  JSON metadata (filterable)     │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│      Compaction Engine          │
│  conversation → summary nodes   │
│  rolling buffer management      │
└─────────────────────────────────┘
```

---

## Key Features

- **Persistent across sessions** — memory survives restarts, context resets, model swaps
- **Supersession by entity_id** — no duplicate accumulation
- **Dual retrieval modes** — semantic similarity + structured JSON queries
- **Domain filtering** — farm, business, health, system, personal, etc.
- **Priority tiers** — critical nodes always load regardless of query
- **Expiry support** — transient nodes auto-archive after ISO datetime
- **Compaction-aware** — conversation summaries feed back into the memory graph

---

## Status

This library is being extracted from the Vigil production system. The architecture is live and battle-tested.

- **Week 1 (now):** Public README — establishes prior art timestamp
- **Weeks 2-3:** PyPI package extraction with unit tests
- **Month 1:** Full documentation and HN/Reddit launch

---

## License

Apache 2.0

---

*Built by Nacre Technology, Australia. March 2026.*
