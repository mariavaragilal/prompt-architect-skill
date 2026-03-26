# Prompt Architect

Turn any rough idea or weak prompt into a precision-crafted one using **4-D methodology** (Deconstruct → Diagnose → Develop → Deliver) and a **6-part anatomy** (Role, Task, Context, Reasoning, Stop Conditions, Output).

Works with Claude, ChatGPT, Gemini, Grok, and any other LLM.

## Structure

```
prompt-architect/
├── SKILL.md                        # Agent Skill
└── references/
    └── techniques.md               # Technique patterns & platform tactics
prompt-architect-standalone.md      # Portable instructions (paste anywhere)
```

## Usage

### As an Agent Skill

Copy `prompt-architect/` into your skills directory. The skill auto-triggers when you ask to write, improve, or audit a prompt.

#### Skill upload - Claude

Upload `prompt-architect.zip` to Claude customizations skills. It contains the full skill packaged for direct use.

### Standalone (any AI tool)

Paste the instructions block from `prompt-architect-standalone.md` into your tool's **custom instructions**, **system prompt**, or **project instructions**. Optionally upload `references/techniques.md` as a knowledge file for full technique depth.

## License

MIT
