# aeo-skills — AI Agent Guide

## Repository Overview

aeo-skills is a **multi-skill monorepo** for Answer Engine Optimization (AEO). Each skill follows the open [AgentSkills](https://agentskills.io) standard and is compatible with Claude Code, OpenCode, OpenClaw, Codex CLI, Cursor, GitHub Copilot, and other AgentSkills-compatible agents.

AEO is not GEO. GEO asks whether generative engines will *cite* a page. AEO asks whether answer engines can *extract a complete, trusted answer* and serve it in featured snippets, AI Overviews, People Also Ask, and assistant replies.

## Directory Structure

```
aeo-skills/
├── CLAUDE.md
├── README.md
├── LICENSE
├── package.json
└── skills/
    ├── aeo-audit/
    │   ├── SKILL.md
    │   ├── README.md
    │   ├── evals/evals.json
    │   └── references/
    │       ├── scoring-guide.md
    │       ├── research.md
    │       ├── agent-readiness.md
    │       └── agents/
    │           ├── aeo-extractability.md
    │           ├── aeo-questions.md
    │           ├── aeo-schema.md
    │           ├── aeo-evidence.md
    │           └── aeo-agents.md
    ├── aeo-fix-answers/
    ├── aeo-fix-questions/
    ├── aeo-fix-schema/
    ├── aeo-compare/
    └── aeo-monitor/
```

## Skill Internal Structure

Every skill under `skills/` MUST follow this structure:

```
skills/<skill-name>/
├── SKILL.md          # Required — skill definition with frontmatter
├── README.md         # Required — human-readable documentation
├── references/       # Optional — scoring guides, templates, subagent instructions
│   └── agents/       # Optional — subagent instruction files
└── evals/            # Optional — evaluation test cases
```

### SKILL.md Conventions

- Frontmatter is YAML between `---` fences
- Required fields: `name`, `description`
- Recommended fields: `version` (semver), `license`, `metadata.scoring_model`
- `name` MUST match the directory name
- `description` includes trigger phrases and a "Use when..." clause
- Body is the full system prompt
- Body MUST be tool-agnostic (no platform-specific tool names)

### Subagent Instruction Files

- Frontmatter fields: `name`, `description`
- `name` format: `aeo-<domain>`
- Duplicate scoring tables for self-containment; `scoring-guide.md` wins on AEO dimensions. `agent-readiness.md` wins on the companion score.

## Writing Style Guide

- Tone: professional, technical, concise
- Audience: developers, SEO, and content teams
- Scoring: 0-100 with sub-dimension breakdowns
- Separate Observed, Inferred, and Needs verification
- Never invent statistics, experts, FAQs, reviews, or schema facts
- Label practitioner heuristics as heuristics
- No emojis unless they are part of a report UI element already specified

## Scoring Source of Truth

`skills/aeo-audit/references/scoring-guide.md` is the SSOT for AEO weights, sub-scores, business-type adjustments, and the snippet eligibility gate. `skills/aeo-audit/references/agent-readiness.md` is the SSOT for the companion Agent Readiness score. Fix skills, compare, and monitor must reference these rather than redefine them.

Composite formula (AEO only):

```
AEO = Extractability×0.35 + Question Coverage×0.25 + Answer Schema×0.20 + Evidence×0.20
```

Agent Readiness is reported beside AEO and is **not** averaged into it.

## Git Workflow

- Branch naming: `feat/<skill-name>-<description>`, `fix/<skill-name>-<description>`
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`)
- One skill per PR when adding new skills
- Update the root README Available Skills table when adding a skill

## Adding a New Skill

1. Create `skills/<skill-name>/`
2. Add `SKILL.md` with `name`, `description`, `version`
3. Add `README.md`
4. Add `references/`, `evals/` as needed
5. Subagent instructions go in `references/agents/`
6. Update root `README.md` and this file
