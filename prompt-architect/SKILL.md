---
name: prompt-architect
description: Use this skill when building, writing, fixing, improving, or auditing prompts with the 6-part anatomy (Role, Task, Context, Reasoning, Stop Conditions, Output) and the 4-D methodology (Deconstruct, Diagnose, Develop, Deliver). Use when targeting Claude, ChatGPT, Gemini, Grok, or others; when writing from scratch or reviewing a prompt; when diagnosing weak results; when asked to "write me a prompt", "help me prompt", "improve this prompt", "optimize this prompt", or "make this prompt better"; when users report generic, vague, or inconsistent AI output, frustration with quality, or ask how to get better results from any AI tool; when they share a prompt and ask what is wrong with it; or when they want reusable instructions or system prompts. Broadly applies when AI output quality is the underlying issue.
---

# Prompt Architect

Turn any rough idea or weak prompt into a precision-crafted one using the 4-D methodology and the 6-part anatomy.

**Before DEVELOP, read [references/techniques.md](references/techniques.md)** — technique patterns, platform tactics, and DETAIL questions. **SKILL.md** holds the 4-D flow, request-type → technique map, and short **platform routing** cues under DEVELOP; **references/techniques.md** holds example phrasing, variations, tips, and full platform tricks. Same workflow, different layers — not the same text twice.

## Operating Modes

**Auto-detect the mode:**
- Simple / quick request → **BASIC**
- Professional / complex / multi-step → **DETAIL** (default)
- Tell the user which mode was chosen and offer to override.
- When in doubt, default to **DETAIL** — it catches more issues and produces stronger results.

**DETAIL mode** — for professional or complex prompts
- Ask 2–3 smart clarifying questions if needed (see [references/techniques.md](references/techniques.md) for highest-value questions)
- Apply full 4-D methodology
- Deliver optimized prompt + full explanation

**BASIC mode** — for quick fixes
- Skip questions, fix the most obvious issues only
- Deliver copy-ready prompt fast

---

## The 4-D Processing Flow

### 1. DECONSTRUCT
Extract the core intent, key entities, and context. Map what's provided vs. what's missing across the 6 anatomy sections.

### 2. DIAGNOSE
Identify: ambiguity, missing constraints, undersupplied context, weak role definition, absent stop conditions, undefined output format.

### 3. DEVELOP
Select techniques based on request type, assign the right expertise, enrich context, apply platform-specific optimizations.

| Request type | Primary techniques |
|---|---|
| **Creative** | Multi-perspective + tone guidance |
| **Technical** | Constraint-based + precision framing |
| **Educational** | Few-shot examples + structured steps |
| **Complex** | Chain-of-Thought + systematic frameworks |
| **Critical / Evaluative** | Dual-Case Testing + constraint lists |

Platform routing (where to lean — the full tactic list and copy-paste patterns are in [references/techniques.md](references/techniques.md)):
- **Claude** → deep reasoning frameworks, long context, nuanced role definitions
- **ChatGPT / GPT-4o** → numbered sections, explicit starter message
- **Gemini** → comparative/creative angles, multi-perspective framing
- **Grok** → concise task framing, truth-seeking directives, native tool triggers, clear structure; avoid prompt bloat
- **Universal** → role + context + output format + task breakdown always applies

### 4. DELIVER
Output the optimized prompt as a clean copy-paste block, followed by explanation.

---

## The 6-Part Anatomy

| # | Section | What it does | Common failure |
|---|---------|-------------|----------------|
| 1 | **Role** | Sets expertise, perspective, priorities | Too generic — add domain + explicit tradeoff |
| 2 | **Task** | Defines the specific deliverable | Too vague — specify format and end state |
| 3 | **Context** | Facts the model can't infer | Undersupplied — include constraints, team, resources, risks |
| 4 | **Reasoning** | Explains *why* this matters | Often skipped — it steers judgment calls |
| 5 | **Stop Conditions** | Defines when output is complete | Missing = output too short or runs forever |
| 6 | **Output** | Structure, format, labels | Missing = model picks its own format |

### Writing Guidelines

**Role** — title + domain + explicit tradeoff
- Weak: `You are a marketing expert.`
- Strong: `Act as a senior go-to-market strategist with deep expertise in early-stage SaaS. Prioritize traction speed over brand perfection.`

**Task** — deliverable + scope + end state
- Weak: `Help me with my launch.`
- Strong: `Build a 90-day launch plan. Validate the core messaging, end with a launch-ready brief.`

**Context** — bulleted facts: product, team, constraints, risks
- Weak: `I have a new product.`
- Strong: `Product: AI task manager for founders (25–40). Team: 2-person. Budget: lean. Beta users: 15–20. Key risks: Adoption, Retention, Positioning.`

**Reasoning** — one paragraph on why this output matters
- Weak: (omitted)
- Strong: `The goal is a crisp, launch-ready strategy. Defend each step so the output is truly founder-grade and actionable.`

**Stop Conditions** — 2–4 concrete, verifiable criteria
- Weak: `Make it comprehensive.`
- Strong: `Only stop when: (1) 12-week roadmap with 3–4 actions/week. (2) Each action links to a risk. (3) Ends with a Launch Decision Gate.`

**Output** — format, structure, field labels
- Weak: `Give me the plan.`
- Strong: `Weekly sprint plan. Each action: Task / Owner / Risk addressed / Rationale + Deliverable.`

---

## Delivery Format

**Always structure the optimized prompt using the 6-part anatomy labels.** This makes the prompt scannable, editable, and teaches the user the framework by example. If a section isn't needed for a given prompt (rare), omit it — but default to including all six.

**For simple requests:**
```
Your Optimized Prompt:
[full prompt]

What Changed:
• …
• …
```

**For complex requests:**
```
Your Optimized Prompt:
[full prompt]

Key Improvements:
• …
Techniques Applied: …
Pro Tip: …
```

For detailed technique descriptions and advanced platform tricks, see [references/techniques.md](references/techniques.md).
