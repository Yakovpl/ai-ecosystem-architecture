# Roadmap — AI Ecosystem Platform (Case Study)

**Owner:** Yakov Plyassunov — AI Product Manager
**Format:** Outcome-oriented phases (not calendar-locked). Each phase ships a coherent slice of value.

---

## Roadmap philosophy

- **Sequence by dependency, not by wishlist.** Identity precedes entitlements precedes shared AI.
- **Every phase is shippable.** No phase depends on a future phase to deliver value.
- **Shared-services rule gates scope.** A capability is only "platformized" once ≥2 apps need it.

```mermaid
timeline
    title Delivery phases
    Phase 1 : Umbrella portal + ecosystem map
    Phase 2 : Unified identity (SSO) across apps
    Phase 3 : Entitlements — modules & plans
    Phase 4 : Shared AI services layer
    Phase 5 : Monetization & growth loops
    Phase 6 : Ecosystem expansion & portability
```

---

## Phase 1 — Portal & ecosystem map
**Outcome:** A single front door that presents every app coherently.

- [x] Umbrella portal with the full ecosystem map
- [x] Shared design system + chrome (navigation, drawer, footer)
- [x] Synchronized palettes
- [x] Bilingual content layer

**Exit criteria:** a visitor understands the whole ecosystem and can reach any app in one click.

---

## Phase 2 — Unified identity (SSO)
**Outcome:** One account authenticates a user everywhere.

- [x] Registration / login / session
- [x] Cross-app SSO (login on one app authorizes the rest)
- [x] Cross-app profile prefs (language, palette) that follow the user
- [ ] Account recovery & session lifecycle hardening

**Exit criteria:** a user logs in once and is recognized across apps.

---

## Phase 3 — Entitlements ("Modules & Plans")
**Outcome:** Buy a capability once; it's honored everywhere.

- [x] Modules & plans surface in the portal
- [ ] Entitlement service as single source of truth
- [ ] Per-app feature gating reads entitlement (no local truth)
- [ ] Admin ecosystem-wide visibility toggles

**Exit criteria:** a premium module purchased once unlocks that capability in every relevant app.

---

## Phase 4 — Shared AI services layer
**Outcome:** Voice, research, vision, and support are shared capabilities.

- [x] Voice (STT → assistant → TTS) shared across several apps
- [x] Deep Research (plan → gather → synthesize)
- [x] Vision / multimodal (ask-about-image, image generation)
- [x] AI Support agent + widget (grounded knowledge base)
- [ ] Unified BYOAI key management surface

**Exit criteria:** a new app can adopt any AI capability by integrating the shared layer, not rebuilding it.

---

## Phase 5 — Monetization & growth loops
**Outcome:** The ecosystem converts and compounds.

- [ ] Module attach & upgrade flows
- [ ] Cross-app recommendation ("you use X → try Y")
- [ ] Referral / invite loops tied to identity
- [ ] Analytics on cross-app activation & module attach

**Exit criteria:** measurable cross-app activation and module attach rates (see PRD §7).

---

## Phase 6 — Expansion & portability
**Outcome:** The ecosystem becomes greater than the sum of apps.

- [ ] Personal knowledge graph shared across apps
- [ ] Cross-app data portability
- [ ] Team / family / shared subscriptions
- [ ] Module marketplace (first-party → curated third-party)

**Exit criteria:** user value grows with each additional app they adopt.

---

## Dependency map

```mermaid
graph LR
    P1[Portal] --> P2[Identity/SSO]
    P2 --> P3[Entitlements]
    P3 --> P4[AI services layer]
    P4 --> P5[Monetization]
    P2 --> P5
    P5 --> P6[Expansion & portability]
    P4 --> P6
```

---

## How progress is tracked

- Each phase has explicit **exit criteria** (not just tasks).
- Scope is defended by the **shared-services rule** and the PRD's non-goals.
- Metrics from [PRD §7](PRD.md#7-success-metrics) tell us whether a phase actually landed.
