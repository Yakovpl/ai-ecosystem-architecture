# AI Ecosystem Platform — Architecture Case Study

> **Product & architecture portfolio** for an AI Product Manager / Technical Product Manager.
> An anonymized case study of a real system I designed and shipped: an ecosystem of interconnected
> AI applications unified by **one identity, one subscription of modules, and a shared AI services layer**.

> ⚠️ **Documentation & portfolio repository.** It contains **no production source code** and
> **no proprietary product/brand names** — it presents the product thinking, system architecture,
> and AI-assisted delivery approach, which is what the role is actually about.

---

## TL;DR

A family of AI-first applications across several domains (personal AI, health, learning, community,
creativity, virtual spaces) sitting behind a single portal. Every application shares:

- **One identity** — a single sign-on (SSO) account works across every app.
- **One wallet of modules** — a capability is purchased once and honored everywhere.
- **One AI services layer** — voice, deep research, vision/multimodal, and AI support are shared, not rebuilt per app.
- **One design system** — synchronized palettes and shared chrome.
- **BYOAI by default** — "Bring Your Own AI": users connect their own model key; data stays client-side where possible.

| | |
|---|---|
| **Role framing** | AI Product Manager / Technical Product Manager |
| **Scope** | ~12 interconnected web applications under one portal |
| **North-star model** | Unified identity → shared modules → shared AI layer |
| **AI strategy** | BYOAI (user-supplied keys) + model-agnostic shared AI services |
| **Delivery method** | AI-assisted development (spec → agent → review → ship) |

---

## What's in this repository

| Document | What it covers |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements: vision, problem, users, goals, scope, success metrics |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture: portal, identity, modules, AI layer, per-app pattern |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Phased roadmap from portal → SSO → AI services → monetization |
| [docs/USER_STORIES.md](docs/USER_STORIES.md) | Epics and user stories with acceptance criteria |
| [docs/AI_WORKFLOWS.md](docs/AI_WORKFLOWS.md) | AI both *in the product* and *used to build the product* |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Technology choices and the reasoning (trade-offs) behind them |
| [diagrams/system-architecture.md](diagrams/system-architecture.md) | Mermaid diagrams: context, container, identity, entitlement, AI flow |

---

## The ecosystem at a glance

```mermaid
graph TD
    Portal["🌐 Umbrella portal"]
    ID["🔑 Unified Identity (SSO)<br/>one account, all apps"]
    Portal --> ID

    subgraph Personal & Social
        A1["Personal AI companion"]
        A2["AI chat & assistant"]
        A3["AI-first social"]
    end
    subgraph Health & Life
        B1["Biology / DNA"]
        B2["Holistic health"]
        B3["Life management"]
    end
    subgraph Knowledge & Creation
        C1["Learning"]
        C2["Creation tools"]
        C3["Secure AI cloud"]
    end
    subgraph Spaces
        D1["Virtual worlds"]
        D2["AI-coordinated spaces"]
    end

    ID --> A1 & A2 & A3
    ID --> B1 & B2 & B3
    ID --> C1 & C2 & C3
    ID --> D1 & D2
```

---

## Why this portfolio format

For an **AI Product Manager**, the deliverable that predicts on-the-job success isn't a code dump —
it's the ability to:

1. **Frame a product** (PRD, users, metrics),
2. **Decompose a system** (architecture, boundaries, trade-offs),
3. **Design AI workflows** (product features *and* the AI-assisted delivery pipeline), and
4. **Sequence delivery** (roadmap, scope control).

This case study demonstrates those four capabilities on a **real, non-trivial ecosystem** — anonymized
so it exposes the *thinking*, not a live business.

---

## Author

**Yakov Plyassunov** — AI Product Manager / Technical Product Manager
Building AI-first product ecosystems with an AI-assisted delivery workflow.

- GitHub: [@Yakovpl](https://github.com/Yakovpl)

> _This repository contains product documentation, architecture, and AI workflows for portfolio
> purposes. It is anonymized and contains no production source code or proprietary names._
