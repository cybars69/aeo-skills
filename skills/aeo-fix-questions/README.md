# aeo-fix-questions

Map questions to URLs and draft honest FAQ answers. Caps stuffing. Does not invent questions the business cannot answer.

## What it does

1. Inventories H1s and existing FAQs
2. Assigns one primary question per URL
3. Drafts 30–60 word answers with `#faq-` IDs
4. Estimates Question Coverage (25% of AEO) before/after

## Usage

```bash
/aeo-fix-questions https://example.com
```

## Output

`questions-fix-{domain}-{date}.md`

## Installation

```bash
npx skills add cybars69/aeo-skills --skill aeo-fix-questions
```
