# System Architecture — AI Ecosystem Platform (Case Study)

**Owner:** Yakov Plyassunov — Technical Product Manager
**Scope:** Conceptual & logical architecture. Anonymized — no infrastructure specifics, no production source.

---

## 1. Architectural goals

| Goal | Architectural response |
|---|---|
| One account everywhere | Central **Identity service** issuing portable session tokens |
| Buy a capability once | Central **Entitlement / modules service** as single source of truth |
| Don't rebuild AI per app | Shared **AI services layer** (voice, research, vision, support) |
| Independent app evolution | Apps are **independently deployable**, integrate via thin contracts |
| Privacy-forward AI | **BYOAI** — user keys used client-side; no third-party keys persisted |

---

## 2. Logical layers

```
┌───────────────────────────────────────────────────────────────┐
│  Presentation:  umbrella portal + ~12 app front-ends           │
│                 shared design system (chrome, palettes)        │
├───────────────────────────────────────────────────────────────┤
│  Platform services (shared, cross-app):                        │
│    • Identity / SSO        • Entitlements (modules & plans)     │
│    • AI services layer     • Admin & app-visibility control     │
├───────────────────────────────────────────────────────────────┤
│  Per-app domain services:  each app owns its own domain        │
│                            logic & data                        │
├───────────────────────────────────────────────────────────────┤
│  AI providers:  user-supplied (BYOAI) + optional free/demo     │
│                 quotas; model-agnostic, swappable back-ends     │
└───────────────────────────────────────────────────────────────┘
```

The core insight: **three horizontal platform services** (identity, entitlements, AI layer) are the
"connective tissue." Everything above them is an app; everything below is a swappable AI back-end.

---

## 3. Platform services

### 3.1 Identity (SSO)
- Owns registration, login, session issuance, and cross-app authentication.
- Front-ends carry a portable token; a login on one app authorizes the others.
- Stores lightweight cross-app profile preferences (e.g. language, theme/palette) so the experience follows the user.
- **Design rule:** apps *read* identity; they never own the user record.

### 3.2 Entitlements — "Modules & Plans"
- Single source of truth for what a user has purchased.
- Capabilities are modeled as **modules** (ecosystem-wide entitlements) rather than per-app SKUs.
- Apps query entitlement to gate premium features; they don't store their own copy of the truth.
- Admin can toggle app/feature **visibility** ecosystem-wide from one control surface.

### 3.3 AI services layer
Shared, model-agnostic capabilities consumed by multiple apps:

| Service | Flow | Consumers (examples) |
|---|---|---|
| **Voice** | speech-to-text → assistant (BYOAI) → text-to-speech | life, health, learning |
| **Deep Research** | plan → gather → synthesize (BYOAI) | learning, creation |
| **Vision / Multimodal** | ask about an image / screenshot; generate images | life, health, learning, creation |
| **AI Support** | grounded knowledge-base agent + widget | portal + most apps |

**Rule:** any AI capability needed by 2+ apps is promoted into this layer instead of being rebuilt.

---

## 4. Per-app pattern

Every application follows the same shape so that adding an app is a *template*, not a redesign:

```mermaid
graph LR
    U[User] --> FE[App front-end]
    FE -->|token| ID[(Identity / SSO)]
    FE -->|entitlement check| ENT[(Modules & Plans)]
    FE -->|voice / research / vision / support| AI[[AI services layer]]
    FE --> DOM[(App domain service + data)]
    AI -.->|BYOAI key, client-side| KEY[User's own AI key]
```

- **Front-end**: shares chrome + design system, injects the SSO session, gates features by entitlement.
- **Domain service**: the app's actual value (health tracking, learning, social graph, etc.).
- **AI calls**: routed through the shared layer; the model is user-supplied by default (BYOAI).

---

## 5. BYOAI (Bring Your Own AI)

BYOAI is both a **privacy** and a **cost** strategy:

- The user connects their own model key.
- Requests are constructed client-side where possible; the user's key is **not persisted** server-side.
- The platform stays **model-agnostic** — back-ends are swappable, and free/demo quotas can front a
  paid back-end without changing app code.

```mermaid
sequenceDiagram
    participant User
    participant App as App front-end
    participant AI as AI services layer
    participant Model as AI provider (user key)

    User->>App: Ask (voice / text / image)
    App->>AI: Build request (task + context)
    AI->>Model: Call with user-supplied key
    Model-->>AI: Completion
    AI-->>App: Structured result
    App-->>User: Rendered answer (spoken / shown)
    Note over App,Model: User key handled client-side; not stored server-side
```

---

## 6. Design system

- One shared chrome (navigation, drawer, footer) injected across apps.
- **Synchronized palettes** — a palette chosen on one app follows the user across the ecosystem via their identity profile.
- Bilingual content via a data-attribute i18n convention.

---

## 7. Key architectural decisions (ADR summary)

| # | Decision | Rationale | Trade-off accepted |
|---|---|---|---|
| ADR-1 | Independently deployable apps, not a monolith | Apps evolve & ship separately | Cross-cutting concerns need shared services |
| ADR-2 | Identity as a standalone service | One account is the whole thesis | SSO must be highly available |
| ADR-3 | Entitlements as single source of truth | Prevents per-app billing drift | Apps must not cache truth |
| ADR-4 | Shared AI services layer | Avoid rebuilding voice/vision/research N times | A shared layer is a shared dependency |
| ADR-5 | BYOAI, model-agnostic back-ends | Privacy + cost control + no vendor lock-in | More client-side complexity |

---

## 8. What is intentionally omitted

To keep this a **safe, anonymized public artifact**, this document omits: brand/product names, server
addresses, ports, credentials, backup/DR specifics, and any production source. None of these are
required to demonstrate the architecture.

_See [diagrams/system-architecture.md](../diagrams/system-architecture.md) for the full diagram set._
