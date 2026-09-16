# Hedge language dictionary

Use this list when scoring Passage Integrity and when rewriting answer blocks.

Hedging is appropriate in legal, medical, and genuinely uncertain science. Do not strip required disclaimers.

## Why it matters for AEO

Answer engines prefer a sentence they can lift. "Acme CRM reduces onboarding time" is extractable. "Acme CRM might somewhat reduce onboarding time in some cases" is not, unless the conditions are spelled out.

Percentages from Aggarwal et al. (2023) apply to **generative citation experiments**, not to featured snippets. Do not quote them as AEO laws.

## Uncertainty (high)

| Word | Pattern |
|------|---------|
| maybe, perhaps, possibly | Remove, or state the condition |
| might, could | Present tense + condition, or `[TODO: evidence]` |

## Qualification (medium)

somewhat, relatively, fairly, rather, quite → quantify or delete.

## Approximation (medium)

about, around, approximately, roughly, nearly → exact figure from source, or keep approximation **and** the source.

## Distancing (high)

seems, appears, tends to, suggests, likely, arguably → "shows" / "is" only when the page's evidence supports it; otherwise keep the hedge and add a source.

## Generalization (medium)

generally, usually, often, sometimes, typically → frequency or segment.

## Weakening (high)

a bit, sort of, kind of, in some ways, it can be said that → delete or specify.

## Allowed hedges

Keep:

- Regulatory "may" ("results may vary" when legally required)
- Quoted hedges from named sources
- Explicit probability with a method ("in 18 of 20 trials")

## Density

```
hedge density = hedge tokens in answer blocks / tokens in answer blocks
```

Target < 0.5% in definition blocks, dek, and FAQ answers. Body narrative may run higher.
