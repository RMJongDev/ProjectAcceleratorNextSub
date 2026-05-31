# Graph Report - .  (2026-04-15)

## Corpus Check
- Corpus is ~1,036 words - fits in a single context window. You may not need a graph.

## Summary
- 25 nodes · 28 edges · 4 communities detected
- Extraction: 86% EXTRACTED · 14% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.77)
- Token cost: 2,500 input · 3,200 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Repo Template & Conventions|Repo Template & Conventions]]
- [[_COMMUNITY_Implementation Log|Implementation Log]]
- [[_COMMUNITY_New Default Agency & Clients|New Default Agency & Clients]]
- [[_COMMUNITY_Robin Developer Profile|Robin Developer Profile]]

## God Nodes (most connected - your core abstractions)
1. `New Default` - 9 edges
2. `Project Kickstart` - 6 edges
3. `Robin de Jong` - 4 edges
4. `Project Accelerator Skill` - 3 edges
5. `.claude/ Configuration` - 3 edges
6. `House Style (NL docs, EN code, ASCII, darkmode)` - 3 edges
7. `Mandatory Implementation Log` - 3 edges
8. `Pragmatic MVP Workstyle` - 3 edges
9. `Implementation Log` - 2 edges
10. `SuperP.AI` - 2 edges

## Surprising Connections (you probably didn't know these)
- `DEPT-style Tone of Voice` --semantically_similar_to--> `House Style (NL docs, EN code, ASCII, darkmode)`  [INFERRED] [semantically similar]
  Docs/Context/developer-context.md → CLAUDE.md
- `Project Accelerator Skill` --conceptually_related_to--> `New Default`  [INFERRED]
  CLAUDE.md → Docs/Context/developer-context.md
- `Pragmatic MVP Workstyle` --rationale_for--> `House Style (NL docs, EN code, ASCII, darkmode)`  [INFERRED]
  Docs/Context/developer-context.md → CLAUDE.md
- `Mandatory Implementation Log` --rationale_for--> `Pragmatic MVP Workstyle`  [INFERRED]
  CLAUDE.md → Docs/Context/developer-context.md
- `Mandatory Implementation Log` --references--> `Implementation Log`  [EXTRACTED]
  CLAUDE.md → Docs/implementation-log.md

## Communities

### Community 0 - "Repo Template & Conventions"
Cohesion: 0.25
Nodes (8): .claude/ Configuration, Docs/ Structure, Four-Phase Kickstart, Graphify Integration, Project Accelerator Skill, Project Kickstart, Settings Team vs Local, Skill Location Convention

### Community 1 - "Implementation Log"
Cohesion: 0.33
Nodes (6): House Style (NL docs, EN code, ASCII, darkmode), Mandatory Implementation Log, DEPT-style Tone of Voice, Pragmatic MVP Workstyle, Log Entry Format, Implementation Log

### Community 2 - "New Default Agency & Clients"
Cohesion: 0.33
Nodes (6): Granokoffie, New Default, Pauline, New Default Services, TwelveLease, VastgoedAtlas AI

### Community 3 - "Robin Developer Profile"
Cohesion: 0.4
Nodes (5): Mendix Platform, Robin de Jong, SuperP.AI, SuperP vs New Default Routing, Technical Background & Stack

## Knowledge Gaps
- **12 isolated node(s):** `Four-Phase Kickstart`, `Docs/ Structure`, `Skill Location Convention`, `Settings Team vs Local`, `Graphify Integration` (+7 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `New Default` connect `New Default Agency & Clients` to `Repo Template & Conventions`, `Implementation Log`, `Robin Developer Profile`?**
  _High betweenness centrality (0.517) - this node is a cross-community bridge._
- **Why does `Project Kickstart` connect `Repo Template & Conventions` to `Implementation Log`?**
  _High betweenness centrality (0.450) - this node is a cross-community bridge._
- **Why does `Project Accelerator Skill` connect `Repo Template & Conventions` to `New Default Agency & Clients`?**
  _High betweenness centrality (0.304) - this node is a cross-community bridge._
- **What connects `Four-Phase Kickstart`, `Docs/ Structure`, `Skill Location Convention` to the rest of the system?**
  _12 weakly-connected nodes found - possible documentation gaps or missing edges._