# Prompt Architect

Transform rough ideas into professional-grade LLM prompts using proven frameworks.

Analyzes your text, images, links, and documents, asks smart clarifying questions, then generates an optimized prompt using the right framework (Chain-of-Thought, Few-Shot, Persona, and more).

## Install

### One-line install (works with most AI coding agents)

```bash
npx skills add Abdullah4AI/prompt-architect
```

**Supported agents:**

| Agent | Skills Directory |
|-------|-----------------|
| Claude Code | `.claude/skills` |
| OpenClaw | `skills` |
| Cline | `.cline/skills` |
| Augment | `.augment/skills` |
| CodeBuddy | `.codebuddy/skills` |
| Command Code | `.commandcode/skills` |
| Antigravity | `agent/skills` |

### ClawHub

```bash
clawhub install prompt-architect
```

### Manual

Clone this repo into your agent's skills directory:

```bash
git clone https://github.com/Abdullah4AI/prompt-architect.git <your-skills-dir>/prompt-architect
```

## What It Does

1. **Ingests** your input (text, images, links, documents)
2. **Asks** 5-10 clarifying questions to fill the gaps
3. **Selects** the right prompt engineering framework
4. **Generates** a polished, copy-ready prompt in a code block

## Included Frameworks

| Framework | Best For |
|-----------|----------|
| Chain-of-Thought (CoT) | Reasoning, math, analysis |
| Few-Shot | Classification, formatting, style matching |
| Persona / Role | Creative tasks, domain expertise |
| Tree-of-Thought | Complex problems, strategic decisions |
| ReAct | Tool use, iterative problem-solving |
| Self-Consistency | High-stakes decisions |
| Prompt Chaining | Multi-step workflows |
| Structured Output | JSON/XML, data extraction |
| Meta-Prompting | Self-improving prompts |
| Constitutional | Safety, brand compliance |
| Multimodal | Images, video, audio + text |
| Zero-Shot | Simple, well-defined tasks |

## What's Inside

```
prompt-architect/
├── SKILL.md                         # Core workflow
└── references/
    ├── frameworks.md                # 12 frameworks with templates
    ├── templates.md                 # 8 ready-to-use prompt templates
    └── quality-criteria.md          # Evaluation rubric + troubleshooting
```

## Example

**You say:**
> Write me a prompt that generates blog posts about tech

**Prompt Architect asks:**
> 1. What topics? (AI, hardware, software, startups?)
> 2. Target audience? (developers, general public, executives?)
> 3. Tone? (casual, professional, opinionated?)
> 4. Length? (500 words, 1000+?)
> 5. Any structure preference? (listicle, narrative, tutorial?)

**You get:** A structured, framework-optimized prompt ready to copy and use.

## License

MIT
