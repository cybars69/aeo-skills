# aeo-compare

Side-by-side AEO scores for 2–3 sites. Same v1.1 rubric as `aeo-audit` (four AEO dimensions plus companion Agent Readiness).

## What it does

1. Audits each site in parallel (4 AEO dimensions + Agent Readiness)
2. Compares sub-scores, snippet gates, and Agent Readiness
3. Shows where the primary site trails
4. Ranks AEO fixes by gap × weight; lists agent-discovery gaps separately

## Usage

```bash
/aeo-compare https://mysite.com https://competitor-a.com https://competitor-b.com
```

## Output

`AEO-COMPARE-{domain}-{date}.md` with per-site `AEO-AUDIT-META` blocks.

## Installation

```bash
npx skills add cybars69/aeo-skills --skill aeo-compare
```
