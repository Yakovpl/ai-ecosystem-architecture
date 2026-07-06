# User Stories — AI Ecosystem Platform (Case Study)

**Owner:** Yakov Plyassunov — AI Product Manager
**Format:** Epics → user stories with acceptance criteria (Given/When/Then).

---

## Epic 1 — Unified identity

> _As a user, I want one account for the whole ecosystem, so I don't manage separate logins._

### US-1.1 — Single sign-on
**As** a returning user
**I want** logging into one app to log me into the others
**So that** I move between apps without re-authenticating.

**Acceptance criteria**
- **Given** I am logged in on App A, **when** I open App B, **then** I am recognized without a new login.
- **Given** I log out on App A, **when** I open App B, **then** my session is no longer active.

### US-1.2 — Preferences follow me
**As** a user
**I want** my language and color palette to follow me across apps
**So that** the experience feels like one product.

**Acceptance criteria**
- **Given** I set a palette on App A, **when** I open App B, **then** App B renders in that palette.
- **Given** I switch language, **when** I navigate the ecosystem, **then** content follows that language.

---

## Epic 2 — Modules & entitlements

> _As a user, I want to buy a capability once and use it everywhere._

### US-2.1 — Buy once, use everywhere
**As** a subscriber
**I want** a purchased module honored in every relevant app
**So that** I never re-buy the same capability.

**Acceptance criteria**
- **Given** I hold the "Voice" module, **when** I open any voice-enabled app, **then** voice is unlocked.
- **Given** my module lapses, **when** I open a gated feature, **then** I see an upgrade prompt, not the feature.

### US-2.2 — Clear gating
**As** a free user
**I want** to clearly see what's premium and what a module unlocks
**So that** I can decide to upgrade.

**Acceptance criteria**
- **Given** I lack a module, **when** I hit a gated feature, **then** I see a lock state + what the module unlocks.
- **Given** I upgrade, **when** I return, **then** the feature is immediately available (no re-login).

---

## Epic 3 — Shared AI capabilities

> _As a user, I want the same powerful AI features across apps._

### US-3.1 — Voice everywhere
**As** a user
**I want** to speak to the app and hear a spoken answer
**So that** I can use AI hands-free.

**Acceptance criteria**
- **Given** the Voice module, **when** I speak, **then** speech is transcribed, answered, and spoken back.
- **Given** no AI key, **when** I try voice, **then** I'm guided to connect a key (BYOAI) or a demo quota.

### US-3.2 — Ask about an image
**As** a user
**I want** to ask questions about an image or screenshot
**So that** I get help with visual content.

**Acceptance criteria**
- **Given** the Vision module, **when** I upload an image and ask, **then** I get a grounded answer about it.

### US-3.3 — Deep research
**As** a learner/creator
**I want** the AI to plan, gather, and synthesize on a topic
**So that** I get a structured result, not a one-line reply.

**Acceptance criteria**
- **Given** the Research module, **when** I submit a topic, **then** I receive a synthesized, sourced result.

---

## Epic 4 — BYOAI (privacy & control)

> _As a privacy-conscious user, I want to use my own AI key and keep my data._

### US-4.1 — Connect my own key
**As** a user
**I want** to connect my own AI provider key
**So that** my usage runs on my account and my data stays with me.

**Acceptance criteria**
- **Given** I enter my key, **when** I run an AI action, **then** it uses my key.
- **Given** I entered my key, **when** I inspect what's stored, **then** my third-party key is not persisted server-side.

---

## Epic 5 — Ecosystem discovery

> _As a user, I want to discover the right app for my need._

### US-5.1 — Ecosystem map
**As** a new visitor
**I want** to see all apps and what each does
**So that** I can pick where to start.

**Acceptance criteria**
- **Given** I land on the portal, **when** I browse, **then** I see every app with a one-line value prop and status.

### US-5.2 — Cross-app suggestion
**As** an active user
**I want** relevant next-app suggestions
**So that** I get more value from the ecosystem.

**Acceptance criteria**
- **Given** I use App A heavily, **when** a related need arises, **then** I'm suggested a relevant App B.

---

## Story map (overview)

```mermaid
graph TD
    subgraph Identity
        A1[SSO] --> A2[Preferences follow me]
    end
    subgraph Entitlements
        B1[Buy once] --> B2[Clear gating]
    end
    subgraph AI
        C1[Voice] --> C2[Vision] --> C3[Research]
    end
    subgraph Privacy
        D1[BYOAI key]
    end
    A1 --> B1 --> C1
    C1 --> D1
```
