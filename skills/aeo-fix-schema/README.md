# aeo-fix-schema

Generate answer-oriented JSON-LD that matches visible content. Will not invent FAQs, ratings, or prices.

## What it does

1. Inventories JSON-LD / microdata / RDFa
2. Scores Answer Schema (20% of AEO)
3. Emits FAQPage, HowTo, QAPage, DefinedTerm, `mainEntity` blocks
4. Flags hidden FAQ nodes as critical parity failures

## Usage

```bash
/aeo-fix-schema https://example.com
```

## Output

| File | Purpose |
|------|---------|
| `schema-{domain}.json` | JSON-LD blocks |
| `schema-fix-{domain}-{date}.md` | Audit notes and install steps |

## Installation

```bash
npx skills add cybars69/aeo-skills --skill aeo-fix-schema
```
