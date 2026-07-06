# Technology Stack & Decisions — AI Ecosystem Platform (Case Study)

**Owner:** Yakov Plyassunov — Technical Product Manager
This document explains **what** the ecosystem is built with and, more importantly, **why** — the
trade-offs behind each choice. Anonymized; no infrastructure specifics are included.

---

## 1. Guiding principles

1. **Boring where it counts.** Prefer proven, well-understood technology for platform services.
2. **Independently deployable apps.** Each app ships on its own cadence.
3. **Model-agnostic AI.** Never hard-couple the product to one AI vendor.
4. **Shared over duplicated.** Cross-app capabilities become shared services.
5. **Privacy-forward.** BYOAI; minimize what sensitive data ever reaches a server.

---

## 2. Stack overview

| Layer | Technology (representative) | Why |
|---|---|---|
| **Front-ends** | Static + progressive HTML/CSS/JS; SPA where needed | Fast to ship, easy to host, low complexity per app |
| **Shared chrome & design system** | Shared CSS + injected JS chrome | One consistent surface across all apps |
| **Identity / SSO** | Dedicated identity service issuing portable tokens | One account is the whole thesis |
| **Entitlements** | Central "modules & plans" service | Single source of truth for what a user owns |
| **App domain services** | Per-app services (API + datastore) | Apps own their domain & data independently |
| **AI services layer** | Model-agnostic services (voice, research, vision, support) | Reuse AI across apps; swap back-ends freely |
| **AI back-ends** | BYOAI (user key) + optional free/demo quotas | Privacy + cost control + no lock-in |
| **Data** | Relational store per domain; vector store where retrieval is needed | Right tool per job; RAG for grounded AI |

> Specific frameworks vary per app by design — the **contracts** (identity token, entitlement check,
> AI service interface) are what keep the ecosystem coherent, not a single mandated framework.

---

## 3. Key decisions & trade-offs

### 3.1 Independently deployable apps (not a monolith)
- **Chosen because:** apps evolve at different speeds and can fail independently.
- **Trade-off:** cross-cutting concerns (auth, billing, AI) must be extracted into shared services.
- **Mitigation:** the three platform services (identity, entitlements, AI) are the shared backbone.

### 3.2 Identity as a standalone service
- **Chosen because:** "one account everywhere" is the core value proposition.
- **Trade-off:** SSO is a critical dependency and must be highly available.
- **Mitigation:** cached sessions and graceful degradation when identity is briefly unavailable.

### 3.3 Entitlements as single source of truth
- **Chosen because:** per-app billing state inevitably drifts.
- **Trade-off:** apps must *read* entitlement, never cache their own truth.
- **Mitigation:** a single service owns modules; apps gate features by querying it.

### 3.4 Model-agnostic AI + BYOAI
- **Chosen because:** avoids vendor lock-in, controls cost, and is privacy-forward.
- **Trade-off:** more client-side complexity and key-handling care.
- **Mitigation:** shared AI layer abstracts providers; user keys handled client-side, not persisted.

### 3.5 Shared design system with synchronized palettes
- **Chosen because:** consistency lowers the learning cost across ~12 apps.
- **Trade-off:** a shared system is a shared constraint on each app's UI freedom.
- **Mitigation:** multiple palettes + theming give apps expressive range within one system.

---

## 4. AI-specific technology posture

| Concern | Posture |
|---|---|
| **Model choice** | Abstracted; the product targets a capability, not a specific model |
| **Keys** | BYOAI first; third-party keys handled client-side and not persisted |
| **Grounding** | Retrieval-before-generation for support and research (reduce hallucination) |
| **Cost** | Free/demo quotas can front a paid back-end without app changes |
| **Portability** | Back-ends are swappable behind the shared AI service interface |

---

## 5. What's deliberately excluded from this doc

To keep this a **safe, anonymized public artifact**, the following are intentionally not published here:
brand/product names, server addresses, ports, credentials, exact hosting topology, backup/DR mechanics,
and any production source. None of these are needed to evaluate the architecture or the decisions.

---

## 6. Summary

The stack is intentionally **plural at the app layer** and **singular at the platform layer**:
many app front-ends and domain services, but **one** identity, **one** entitlement source of truth,
and **one** model-agnostic AI layer. That shape is what turns a pile of apps into an *ecosystem*.
