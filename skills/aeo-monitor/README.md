# aeo-monitor

Re-audit against a previous AEO report. Tracks regressions and remaining rubric points.

## What it does

1. Parses `AEO-AUDIT-META` from a baseline file
2. Runs a fresh v1.1 AEO audit (including Agent Readiness)
3. Diffs AEO dimensions, Agent Readiness, sub-scores, and issues
4. Writes a chained META block for the next run

## Usage

```bash
/aeo-monitor https://mysite.com
```

Optional: pass the baseline markdown path if several reports exist.

## Output

`AEO-MONITOR-{domain}-{date}.md`

## Installation

```bash
npx skills add cybars69/aeo-skills --skill aeo-monitor
```
