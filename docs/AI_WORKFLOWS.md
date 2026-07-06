# AI Workflows — AI Ecosystem Platform (Case Study)

**Owner:** Yakov Plyassunov — AI Product Manager
This document covers AI in **two** dimensions:

1. **AI in the product** — the shared AI capabilities users experience.
2. **AI in the delivery** — how the product itself is built with an AI-assisted workflow.

Both matter for the AI Product Manager role: you must design AI features *and* run an AI-native team.

---

## Part 1 — AI in the product

### 1.1 Shared AI services

| Capability | Pipeline | Product surfaces |
|---|---|---|
| **Voice** | speech-to-text → assistant (BYOAI) → text-to-speech | life, health, learning |
| **Deep Research** | plan → gather → synthesize | learning, creation |
| **Vision / Multimodal** | image/screenshot understanding; image generation | life, health, learning, creation |
| **AI Support** | grounded knowledge-base agent + up-sell awareness | portal + most apps |

### 1.2 Voice pipeline

```mermaid
sequenceDiagram
    participant U as User
    participant FE as App front-end
    participant STT as Speech-to-Text
    participant AI as Assistant (BYOAI)
    participant TTS as Text-to-Speech

    U->>FE: 🎙️ speaks
    FE->>STT: audio
    STT-->>FE: transcript
    FE->>AI: transcript + context
    AI-->>FE: answer
    FE->>TTS: answer text
    TTS-->>FE: audio
    FE-->>U: 🔊 spoken reply
```

### 1.3 Deep Research pipeline

```mermaid
graph LR
    Q[User topic] --> Plan[Plan sub-questions]
    Plan --> Gather[Gather evidence]
    Gather --> Synth[Synthesize structured answer]
    Synth --> Out[Sourced result to user]
```

### 1.4 AI Support agent
- Grounded on a curated knowledge base (retrieval before generation).
- Answers support questions, and is **entitlement-aware** so it can suggest the right module.
- Runs as a shared widget so every app gets support without rebuilding it.

### 1.5 BYOAI principle (product-level)
- Default path uses the **user's own model key**.
- Free/demo quotas can front a paid back-end without app changes (model-agnostic).
- Third-party keys are handled client-side and not persisted server-side.

---

## Part 2 — AI-assisted delivery workflow

The product is built with a **spec → agent → review → ship** loop. AI does the mechanical work;
the human owns intent, review, and judgment.

```mermaid
graph LR
    Spec[1 Spec / PRD slice] --> Prompt[2 Prompt the coding agent]
    Prompt --> Gen[3 AI generates change]
    Gen --> Review[4 Human review + verify]
    Review -->|issues| Prompt
    Review -->|ok| Ship[5 Ship]
    Ship --> Learn[6 Capture learnings]
    Learn --> Spec
```

### 2.1 Roles in the loop

| Step | Owner | AI's job | Human's job |
|---|---|---|---|
| Spec | Human (PM) | draft options | decide intent, scope, acceptance criteria |
| Prompt | Human | — | give precise, bounded instructions |
| Generate | AI agent | produce the change | — |
| Review | Human | self-explain diff | verify behavior, catch regressions |
| Ship | Human | prep commit/PR text | own the release decision |
| Learn | Human | summarize | update spec / playbook |

### 2.2 Prompting principles
- **Bound the task.** One coherent change per prompt; name the exact files.
- **State the contract.** Inputs, outputs, and acceptance criteria up front.
- **Prefer templates.** Once one app/module is right, replicate the pattern.
- **Review is non-negotiable.** AI drafts; the human verifies behavior, not just the diff.
- **Never ship secrets.** Public artifacts get an explicit "no infra secrets / no proprietary names" pass.

### 2.3 Example prompt (reusable)

> Create a professional documentation artifact for an AI Product Manager portfolio.
> It must contain **no private production source** and **no proprietary product names** — only product
> thinking, architecture, AI workflows, roadmap, and user stories.
> Use professional English and Mermaid diagrams. Keep it anonymized and safe to publish.

### 2.4 Why this matters for the role
An AI Product Manager who *runs* an AI-assisted delivery loop can:
- compress spec→ship cycle time,
- keep humans on intent & review (where judgment lives),
- and scale output by templating proven patterns —
which is exactly the leverage this case study demonstrates.
