# Product Requirements Document — AI Ecosystem Platform (Case Study)

**Document type:** PRD (anonymized portfolio case study)
**Owner:** Yakov Plyassunov — AI Product Manager
**Status:** Living document
**Audience:** Product, engineering, and hiring reviewers

---

## 1. Vision

An umbrella portal for an ecosystem of AI-first applications. Instead of forcing users to create an
account, learn a UI, and re-buy AI features in every product, the ecosystem gives them **one identity,
one subscription of modules, and one shared AI layer** that follows them across every application —
from a personal AI companion to health, learning, creativity and virtual spaces.

---

## 2. Problem statement

Today's AI products are fragmented:

- **Account fatigue** — every AI tool is a new signup, a new password, a new profile.
- **Feature re-purchase** — voice, research, vision are rebuilt and re-billed in each app.
- **Vendor lock-in on models** — users can't bring their own model/key and control their data.
- **Inconsistent UX** — each app looks and behaves differently, raising the learning cost.

**The gap:** there is no *connective tissue* — no shared identity, entitlement, and AI-capability
layer — beneath a coherent family of AI applications.

---

## 3. Goals & non-goals

### Goals
- **G1.** A single account (SSO) that authenticates a user across every application in the ecosystem.
- **G2.** A shared entitlement model ("modules") so a capability bought once is honored everywhere.
- **G3.** A reusable AI services layer (voice, research, vision, support) consumed by every app.
- **G4.** A **BYOAI** model: users can connect their own AI key; sensitive data stays client-side where feasible.
- **G5.** A consistent, themeable design system across all apps.

### Non-goals
- **NG1.** Not building a single monolith — apps stay independently deployable.
- **NG2.** Not locking users to one AI vendor — the AI layer is model-agnostic.
- **NG3.** Not a general-purpose third-party app store (initially first-party apps only).

---

## 4. Target users & personas

| Persona | Need | How the ecosystem serves them |
|---|---|---|
| **The Self-Optimizer** | Track health, habits, goals in one place | Life + Health + Biology apps under one login |
| **The Learner/Creator** | Learn, then create with AI | Learning → Creation apps with shared AI credits |
| **The Everyday AI user** | A companion + chat that remembers them | Companion + Chat apps sharing profile & modules |
| **The Privacy-conscious user** | Use AI without surrendering data | BYOAI: own key, client-side data |
| **The Community member** | Connect around shared interests | Social apps with the same identity |

---

## 5. Scope (v1 → v2)

### In scope (v1)
- Umbrella portal presenting the full ecosystem map.
- Unified identity service (registration, login, session, cross-site SSO).
- Shared "modules & plans" entitlement surface.
- One shared AI services layer (voice → assistant → response; research; vision; support).
- Shared design system with synchronized palettes.

### Later (v2+)
- Cross-app data portability and a personal knowledge graph.
- Marketplace of AI modules.
- Team / family accounts and shared subscriptions.

---

## 6. Key product principles

1. **Identity is the platform.** Everything hangs off one account.
2. **Buy a capability once.** Modules are ecosystem-wide entitlements, not per-app SKUs.
3. **BYOAI first.** The user's key and data come first; the platform is model-agnostic.
4. **Shared, not duplicated.** Any capability used by 2+ apps becomes a shared service.
5. **Consistent surface.** One design system; synchronized palettes.

---

## 7. Success metrics

| Metric | Why it matters | Target signal |
|---|---|---|
| **Cross-app activation** | Proves the "one identity" thesis | % of users active in ≥2 apps within 30 days |
| **Module attach rate** | Proves shared entitlements convert | % of accounts holding ≥1 paid module |
| **AI-layer reuse** | Proves the shared services pay off | # apps consuming shared AI services / total apps |
| **BYOAI adoption** | Proves the privacy positioning | % of AI sessions run on a user-supplied key |
| **Time-to-second-app** | Measures ecosystem pull | median days from signup to first use of a 2nd app |

---

## 8. Risks & mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| SSO becomes a single point of failure | High | Cached sessions, graceful degradation, health checks |
| Entitlement drift between apps | Medium | Single source of truth for modules; apps read, don't own |
| BYOAI key handling | High | Client-side handling, never persist third-party keys server-side |
| Scope sprawl across ~12 apps | High | Shared-services rule: don't rebuild what 2+ apps need |

---

## 9. Open questions

- What is the minimum module granularity users actually reason about?
- Should the AI services layer expose a public contract for future third-party apps?
- How is entitlement reconciled offline / under network partition?

_See [ROADMAP.md](ROADMAP.md) for how this PRD is sequenced into delivery phases._
