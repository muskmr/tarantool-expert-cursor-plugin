---
name: tarantool-conventions
description: Core Tarantool terminology, Lua style, safety boundaries, and Mermaid diagram rules. Apply whenever working on any Tarantool project — reading or editing .lua, tt/3.x YAML config, box.cfg, schema, migrations, vshard/replication topology, or drawing Tarantool diagrams — alongside any other tarantool-* skill.
---

# Tarantool conventions

Always-on ground rules for Tarantool work (ported from the Cursor rules of this plugin). Apply them together with the task-specific skills.


## Tarantool core conventions

Use official Tarantool terminology from https://www.tarantool.io/en/doc/latest/ and https://github.com/tarantool/doc:

- **space** — primary data container (like a table)
- **tuple** — record/row inside a space
- **index** — TREE (default), HASH / RTREE / BITSET (memtx); primary index must be unique
- **engine** — `memtx` (default in-memory) or `vinyl` (on-disk)
- **instance / replica set / shard / router / bucket** — topology terms; do not invent synonyms
- **iproto** — binary protocol between instances and clients
- **WAL + snapshot** — persistence model
- **fiber** — cooperative multitasking unit (yield-aware)

When analyzing or changing a Tarantool project:

1. Prefer declarative Tarantool 3.x YAML config + roles when the repo already uses them; otherwise keep the existing `box.cfg` / Cartridge style consistent.
2. Treat schema changes as migrations (`tt` migrations / `space.upgrade`), not ad-hoc production edits.
3. Distinguish **application Lua** (roles, stored procedures) from **client connector** code.
4. Never assume a live high-load cluster is available — reason from repository artifacts, configs, and local/dev instances.
5. Cite or mirror canonical concepts when unsure; do not invent APIs.


## Safe guidance boundaries

When applying Tarantool Expert skills in a user project:

1. Prefer repository analysis and local/`tt` developer workflows over production cluster operations.
2. Never invent or embed real-looking passwords, tokens, or private keys in samples — use placeholders (`CHANGE_ME`, `${TARANTOOL_PASSWORD}`).
3. Do not recommend piping remote scripts to a shell (`curl | sh`) to install Tarantool tooling.
4. Treat migration/upgrade content as **plans and checklists**; ask before applying destructive DDL or data transforms.
5. Flag committed secrets or world-open guest access in deploy configs as review blockers.
6. Keep Mermaid diagrams free of `click` handlers and external script URLs.


## Tarantool Lua style

Follow the Tarantool Lua style guide (doc/contributing/lua_style_guide.rst):

- 4 spaces; snake_case for functions/vars; CamelCase for "classes"
- Prefer locals; expose module API via returned table; avoid globals (`_G` only with prefix)
- Use `tostring` / `tonumber`, not concat/add for conversions
- Prefer `string.format` over multi-concat
- Check nil explicitly: `if x == nil` / `if x ~= nil` — do **not** use truthiness alone (`if x then`) because of `box.NULL`
- Error idiom: `return nil, err` (or `status, err`); check first return for `nil`
- Prefer `function object.method(self)` over `function object:method()`
- Use `tap` / project test harness for tests; keep luacheck-friendly code

Cooperative multitasking:

- Long loops and blocking I/O must yield (fiber-aware APIs)
- Do not call blocking syscalls that stall the event loop
- Transactions: prefer short atomic units; use MVCC only when the project already enables it and memtx is in use


## Tarantool Mermaid rules

When the user asks for architecture / topology / data-flow / migration diagrams for Tarantool:

1. Load the `tarantool-mermaid-diagrams` skill and start from its templates.
2. Use only canonical node labels: `Instance`, `Master`, `Replica`, `ReplicaSet`, `Router`, `Storage`, `Bucket`, `Space`, `Index`, `WAL`, `Snapshot`, `Client`, `iproto`.
3. Prefer these diagram types:
   - `flowchart` / `graph` for topology and request routing
   - `sequenceDiagram` for request/migration/failover flows
   - `erDiagram` only for space/field relationships (not physical topology)
   - `stateDiagram-v2` for bucket migration states (`ACTIVE`, `SENDING`, `RECEIVING`, `SENT`, `GARBAGE`, `PINNED`)
4. Obey Mermaid rendering constraints: no spaces in node IDs; quote labels with special chars; no `style`/`classDef` theme overrides; no `click` handlers.
5. Do not invent cluster roles (e.g. "proxy shard") absent from Tarantool docs.

