# System Architecture Diagrams — AI Ecosystem Platform (Case Study)

A set of Mermaid diagrams describing the ecosystem at increasing levels of detail.
Anonymized — generic app labels, no proprietary names. (Rendered automatically on GitHub.)

---

## 1. System context (C4 level 1)

```mermaid
graph TD
    User(("👤 User"))
    Admin(("🛠️ Admin"))

    subgraph ECO["AI ecosystem"]
        Portal["🌐 Portal + ~12 apps"]
        Platform["🧩 Platform services<br/>identity · entitlements · AI layer"]
    end

    AIProv["🤖 AI providers<br/>BYOAI + optional quotas"]

    User -->|one account| Portal
    Portal --> Platform
    Platform -->|model-agnostic| AIProv
    Admin -->|visibility toggles| Platform
```

---

## 2. Container view (C4 level 2)

```mermaid
graph TD
    subgraph Frontends["Front-ends (shared design system)"]
        P[Portal]
        A1[Companion app]
        A2[Chat app]
        A3[Health app]
        An[… more apps]
    end

    subgraph Platform["Platform services (shared)"]
        ID[(Identity / SSO)]
        ENT[(Modules & Plans)]
        AILayer[[AI services layer]]
        ADM[(Admin / app visibility)]
    end

    subgraph Domain["Per-app domain services"]
        D1[(App domains + data)]
    end

    AIback["🤖 AI back-ends (BYOAI)"]

    P --> ID
    A1 --> ID
    A2 --> ID
    A3 --> ID
    An --> ID

    A1 --> ENT
    A3 --> ENT
    A1 --> AILayer
    A3 --> AILayer

    A1 --> D1
    A3 --> D1

    AILayer --> AIback
    ADM --> ENT
    ADM --> P
```

---

## 3. Identity / SSO flow

```mermaid
sequenceDiagram
    participant U as User
    participant AppA as App A
    participant ID as Identity service
    participant AppB as App B

    U->>AppA: Log in
    AppA->>ID: Authenticate
    ID-->>AppA: Portable session token
    AppA-->>U: Logged in

    U->>AppB: Open App B
    AppB->>ID: Validate carried token
    ID-->>AppB: Valid (same user)
    AppB-->>U: Recognized, no new login
```

---

## 4. Entitlement (module) check

```mermaid
sequenceDiagram
    participant U as User
    participant App as App front-end
    participant ENT as Entitlements service

    U->>App: Open a premium feature
    App->>ENT: Does user hold module X?
    alt Has module
        ENT-->>App: Yes
        App-->>U: Feature unlocked
    else Lacks module
        ENT-->>App: No
        App-->>U: Upgrade prompt (what X unlocks)
    end
```

---

## 5. AI request flow (BYOAI)

```mermaid
sequenceDiagram
    participant U as User
    participant App as App front-end
    participant AI as AI services layer
    participant M as AI provider (user key)

    U->>App: Voice / text / image request
    App->>AI: Task + context
    AI->>M: Call with user-supplied key
    M-->>AI: Completion
    AI-->>App: Structured result
    App-->>U: Rendered / spoken answer
    Note over App,M: Key handled client-side; not persisted server-side
```

---

## 6. Layered architecture (summary)

```mermaid
graph TD
    L1["Presentation: portal + app front-ends + design system"]
    L2["Platform: identity · entitlements · AI services · admin"]
    L3["Domain: per-app services & data"]
    L4["AI back-ends: BYOAI + optional free/demo quotas"]

    L1 --> L2 --> L3
    L2 --> L4
```

> These diagrams describe the **logical** architecture only. Product names, infrastructure specifics
> (addresses, ports, credentials, hosting topology) are intentionally excluded from this public repo.
