# aeo-fix-answers

Rewrite passages so answer engines can extract them. Preserves meaning. Does not invent data.

## What it does

1. Splits the page into paragraphs
2. Flags buried leads, hedges, pronouns, missing evidence, wrong formats
3. Rewrites toward direct-answer leads, 12–25 word claims, lists/tables
4. Estimates Extractability (35% of AEO) before/after using the audit rubric

## Usage

```bash
/aeo-fix-answers https://example.com/docs/what-is-x
```

Or paste copy into the chat.

## Output

`answers-fix-{domain}-{date}.md` — diagnosis, rewrites, full body, validation checklist.

## Installation

```bash
npx skills add cybars69/aeo-skills --skill aeo-fix-answers
```
