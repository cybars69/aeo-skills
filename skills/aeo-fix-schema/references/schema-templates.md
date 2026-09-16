# Answer schema templates

Fill only Observed facts. Leave `[TODO]` for the rest. All examples use JSON-LD.

## FAQPage + WebPage.mainEntity

Use when ≥3 questions and answers are visible.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebPage",
      "@id": "https://example.com/pricing#webpage",
      "url": "https://example.com/pricing",
      "name": "[TODO: page title]",
      "mainEntity": { "@id": "https://example.com/pricing#faq" }
    },
    {
      "@type": "FAQPage",
      "@id": "https://example.com/pricing#faq",
      "mainEntity": [
        {
          "@type": "Question",
          "@id": "https://example.com/pricing#faq-what-is-included",
          "name": "[TODO: visible question]",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "[TODO: visible answer, same wording]"
          }
        }
      ]
    }
  ]
}
```

## HowTo

Use only if numbered steps are on the page.

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "[TODO: visible how-to title]",
  "description": "[TODO: 1-sentence outcome]",
  "totalTime": "[TODO: ISO-8601 if stated, else omit]",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "[TODO: step heading]",
      "text": "[TODO: step body]"
    }
  ]
}
```

## DefinedTerm

```json
{
  "@context": "https://schema.org",
  "@type": "DefinedTerm",
  "name": "[TODO: term]",
  "description": "[TODO: visible definition]",
  "inDefinedTermSet": "https://example.com/glossary"
}
```

## Organization (identity, not a substitute for answers)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[TODO]",
  "url": "https://example.com",
  "logo": "[TODO: absolute URL if on page]"
}
```

## Speakable

Include `cssSelector` values that exist in the fetched HTML (for example `#product-overview`). Omit the property if selectors are hypothetical.

Do not add `AggregateRating` in these templates.
