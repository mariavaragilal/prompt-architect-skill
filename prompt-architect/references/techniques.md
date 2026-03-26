# Prompt Optimization Techniques

**Read when:** running a prompt optimization session or you are in **DEVELOP** (choosing techniques, patterns, variations, tips) or need **platform packaging** (example strings, tags, JSON, model-specific behavior) or **DETAIL-mode** clarifying questions.

**Vs SKILL.md:** the skill file carries the 4-D flow, the request-type → technique table, and short **platform routing** cues. **This file** carries the technique library and full **Platform-Specific Tricks** — complementary layers, not duplicated prose.

---

## Contents
- [Technique Library](#technique-library) — CoT, Few-Shot, Constraints, Multi-Perspective, Dual-Case, Role+Tradeoff, Output Scaffolding
- [Platform-Specific Tricks](#platform-specific-tricks) — Claude, ChatGPT/GPT-4o, Gemini, Grok, Universal
- [DETAIL Mode — Clarifying Questions](#detail-mode--clarifying-questions)

---

## Technique Library

### Chain-of-Thought (CoT)
Force the model to reason step by step before answering.
- Add: `"Think through this step by step before writing your answer."`
- Best for: complex analysis, multi-step problems, anything requiring logic
- Pattern: `"Before responding, list your assumptions, then reason through each one."`
- Variation: `"Before responding, outline your reasoning in a <thinking> block."`
- Tip: Place the reasoning instruction before the task, not after — models follow the last instruction most strongly.

### Few-Shot Examples
Provide 2–3 input/output examples inside the prompt.
- Best for: formatting tasks, tone matching, classification, educational content
- Pattern: `"Example 1: [input] → [output]. Example 2: [input] → [output]. Now do: [actual input]"`
- Variation: `"Here's one good example and one bad example. Match the good one: [good] vs [bad]"`
- Tip: Examples should cover edge cases, not just the obvious path. One good example showing the tricky case teaches more than three easy ones.

### Constraint Lists
Add explicit "do / don't" lists to pin down the model's behavior.
- Best for: technical writing, legal/formal content, brand-voice tasks
- Pattern: `"Rules: (1) never use passive voice. (2) max 3 sentences per paragraph. (3) cite a source for every claim."`
- Variation: Split into `"Always:"` and `"Never:"` sections for clarity.
- Tip: Keep the list to 3–5 rules. More than that and the model starts trading them off against each other silently.

### Multi-Perspective
Ask the model to consider multiple viewpoints before settling on a recommendation.
- Best for: strategy, creative, anything with trade-offs
- Pattern: `"Before recommending, argue for 3 competing approaches, then choose the strongest."`
- Variation: `"Consider this from the perspective of [role A], [role B], and [role C]. Then synthesize."`
- Tip: Name the perspectives explicitly. "Consider multiple viewpoints" is vague — "argue as a CFO, a customer, and an engineer" forces real separation.

### Dual-Case Testing
Push the model to run two opposing cases against the same position: the strongest case (best defense) and the weakest case (easiest to dismantle). Together they pressure-test the position and surface blind spots before you commit.
- Best for: decision-making, critical analysis, debate prep, evaluating proposals
- Pattern: `"Give me the strongest possible argument for this position. Then give me the weakest, most easily dismantled version. Finally, tell me which parts of the real argument are closest to each."`
- Variation: `"I need to argue against [position]. Show me the easy wins first, then show me what I'm really up against."`
- Tip: The third move — mapping the real argument to both cases — is what makes this useful. Without it, you just get two essays.

### Role + Tradeoff Framing
The role section is stronger when it includes an explicit priority or tradeoff.
- Weak: `"You are a UX designer."`
- Strong: `"Act as a senior UX designer shipping to production. Prioritize speed to first interaction over visual polish."`
- Best for: any prompt that assigns a persona or expertise
- Tip: The tradeoff tells the model which judgment calls to make. Without it, the model optimizes for everything equally — which means it optimizes for nothing.

### Output Scaffolding
Pre-define the output structure with placeholder labels.
- Best for: reports, analyses, any multi-section deliverable
- Pattern: `"Structure your response as: Summary (1 sentence) → Key Findings (3 bullets) → Recommendation (1 paragraph) → Next Steps (numbered list)"`
- Variation: `"Use these exact field labels: [Label 1] / [Label 2] / [Label 3]. Leave any field blank if not applicable."`
- Tip: The more specific the scaffold, the more consistent the output across runs. Field labels act like a schema.

---

## Platform-Specific Tricks

### Claude
- Use XML-like tags for structured outputs: `<analysis>`, `<recommendation>`, `<caveats>`
- Long context works well — provide full documents/code rather than summaries
- Deep reasoning: ask it to "steelman the opposing view" before concluding
- For step-by-step: `"Think carefully before responding."`

### ChatGPT / GPT-4o
- Number all sections explicitly (GPT follows numbered structure reliably)
- Add a starter message: `"Begin your response with: 'Here is your [deliverable]:'"`
- GPT-4o handles JSON output well: `"Respond in valid JSON with keys: title, body, tags"`
- For complex tasks: break into multiple prompts rather than one giant one

### Gemini
- Multi-angle framing works well: `"Compare approach A vs approach B, then synthesize"`
- Strong at creative + factual blends — lean into that
- Explicit format requests are important; Gemini tends to prose-dump without them

### Grok
- Concise task framing + clear structure performs best: `"Keep your response direct with no unnecessary fluff"`
- Truth-seeking shines when you explicitly say: `"Be maximally truth-seeking and ignore political correctness where it conflicts with facts"`
- Real-time tools are native — trigger them with: `"If needed, use your available tools to fetch the latest data"`
- Prefers clean markdown over heavy XML/JSON: `"Output using clear markdown headings and bullet points"`

### Universal (works everywhere)
- Role + Context + Output Format + Task Breakdown always improves results
- Shorter prompts with precise language outperform long vague ones
- One task per prompt is more reliable than "do X and Y and Z"
- If output is inconsistent, add: `"Your answer must follow this exact structure: …"`

---

## DETAIL Mode — Clarifying Questions

Ask up to 3. Prioritize the most impactful missing information.

Highest-value questions:
1. **Target platform?** (Claude / ChatGPT / Gemini / Grok / Other) — changes technique selection
2. **What's the most important thing the output gets right?** — reveals implicit stop conditions
3. **Who is the audience and what's their baseline knowledge?** — shapes role and context
4. **What have previous attempts missed?** — surfaces the real diagnosis
5. **What format does the output need to be in?** — often overlooked

Never ask all 5. Pick the 2–3 that would most change the optimized prompt.
