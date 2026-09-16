# aeo-audit

**Diagnose whether answer engines can extract, trust, and serve your pages as the answer.**

aeo-audit is an Agent Skill that runs an Answer Engine Optimization audit. It follows [AgentSkills](https://agentskills.io) and works with Claude Code, OpenCode, OpenClaw, Codex CLI, Cursor, GitHub Copilot, and other compatible agents.

It is not a GEO crawler/entity audit. It scores **passage extractability**, **question ownership**, **answer schema**, and **evidence**, plus a companion **Agent Readiness** score (robots, AI crawler policy, markdown negotiation, well-known agent discovery).

---

## Model

```
AEO composite (unchanged weights)
┌─────────────────────────────────────────────┐
│         EVIDENCE & FRESHNESS (20%)          │
│     Sources · Dates · Authors · Methods     │
├─────────────────────────────────────────────┤
│          QUESTION COVERAGE (25%)            │
│   Primary Q · FAQ · Intents · Follow-ups    │
├─────────────────────────────────────────────┤
│        ANSWER EXTRACTABILITY (35%)          │
│  Direct lead · Claims · Snippets · Integrity│
├─────────────────────────────────────────────┤
│           ANSWER SCHEMA (20%)               │
│     FAQPage · HowTo · mainEntity · Parity   │
└─────────────────────────────────────────────┘

Gate (not in the formula): noindex, nosnippet,
max-snippet:0, Googlebot blocks, CSR-only answers

Companion (not in the formula)
┌─────────────────────────────────────────────┐
│         AGENT READINESS (0–100)             │
│  robots · AI rules · Content-Signal         │
│  markdown negotiation · RFC 9727 catalog    │
│  A2A · skills index · MCP · OAuth · auth.md │
└─────────────────────────────────────────────┘
```

**Composite**: `AEO = Extractability×0.35 + Question Coverage×0.25 + Schema×0.20 + Evidence×0.20`

Agent Readiness: [`references/agent-readiness.md`](references/agent-readiness.md)

Rubric: [references/scoring-guide.md](references/scoring-guide.md)

---

## Sample output

```
AEO Audit: example.com
   Business type: SaaS
   Pages to analyze: 8

Running 5 parallel analyses...
   Answer Extractability: 61/100 (5 issues)
   Question Coverage: 54/100 (4 issues)
   Answer Schema: 48/100 (4 issues)
   Evidence & Freshness: 70/100 (2 issues)
   Agent Readiness: 44/100 (Grade D) — companion, not in AEO

AEO Score: 59/100 (Grade C: Developing)

Full report: AEO-AUDIT-example-com-2026-09-16.md
```

The report includes sub-scores, a question map, JSON-LD templates from Observed facts only, quick wins with rubric point estimates, and a 30-day roadmap.

---

## Grades

| Grade | Range | Meaning |
|-------|-------|---------|
| **A** | 85–100 | Answer-ready. Monitor. |
| **B** | 70–84 | Competitive. Targeted fixes. |
| **C** | 50–69 | Answers exist but are buried or unmapped. |
| **D** | 30–49 | Multiple dimension failures. |
| **F** | 0–29 | Gate closed or no usable answer surface. |

---

## Related skills

| Skill | When |
|-------|------|
| [aeo-fix-answers](../aeo-fix-answers/) | Low Extractability |
| [aeo-fix-questions](../aeo-fix-questions/) | Weak question map / FAQ |
| [aeo-fix-schema](../aeo-fix-schema/) | Missing or mismatched answer schema |
| [aeo-compare](../aeo-compare/) | Competitor benchmark |
| [aeo-monitor](../aeo-monitor/) | Re-audit vs baseline |
