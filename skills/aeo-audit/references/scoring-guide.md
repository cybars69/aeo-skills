# AEO Audit Scoring Guide

> **Single source of truth (SSOT)** for weights, sub-scores, gates, and business-type adjustments. Subagent files duplicate tables for self-containment. If they disagree, this file wins.

**Scoring Model Version: v1.1** — Four AEO dimension scores are comparable to v1. v1.1 adds a companion **Agent Readiness** score (not in the AEO formula). Do not compare AEO scores with GEO scores.

---

## Composite formula

```
AEO Score = Extractability × 0.35
          + Question Coverage × 0.25
          + Answer Schema × 0.20
          + Evidence × 0.20
```

Round the composite to the nearest integer. Cap every sub-score at its maximum. Never invent points for evidence you did not collect.

### Weight rationale

| Dimension | Weight | Why |
|-----------|--------|-----|
| Answer Extractability | 35% | Answer engines select passages, not pages. If the answer is not extractable, schema and FAQs cannot recover it. |
| Question Coverage | 25% | Ownership of the asked question (and likely follow-ups) determines *which* page can be the answer. |
| Answer Schema | 20% | Structured answers help engines map Q→A and keep content/schema parity. Not a ranking guarantee. |
| Evidence & Freshness | 20% | Engines discount undated, unsourced, anonymous claims. Generative citation studies also reward stats and quotations (Aggarwal et al., 2023). |

### What this score is not

- Not a ranking predictor
- Not a live AI Overview / ChatGPT mention tracker
- Not interchangeable with a GEO score
- Not proof that Google will show a FAQ rich result
- Not an Is It Agent Ready pass/fail clone (that scanner is optional corroboration)
- Agent Readiness is **not** blended into the AEO composite

---

## Score bands

| Grade | Range | Label | Interpretation |
|-------|-------|-------|----------------|
| **A** | 85–100 | Answer-ready | Passages are extractable, questions are owned, evidence is dated. Maintain and monitor. |
| **B** | 70–84 | Competitive | Specific gaps. Targeted rewrites and schema can move this in weeks. |
| **C** | 50–69 | Developing | Answers exist but are buried, hedged, or unmapped to questions. |
| **D** | 30–49 | Needs work | Multiple dimensions fail. Fix the gate and extractability first. |
| **F** | 0–29 | Blocked or empty | No usable answer surface, or the snippet gate is closed. |

---

## Snippet eligibility gate (outside the formula)

Run this **before interpreting** the four dimension scores. The gate does **not** change arithmetic. It tells the reader whether the scores are actionable.

Fire a **CRITICAL** banner when any of these are Observed:

| Check | Fail condition | Why it matters |
|-------|----------------|----------------|
| Googlebot robots | `Disallow` for Googlebot on the audited URLs | Featured snippets and AI Overviews need Googlebot access |
| Indexability | `noindex` (meta or `X-Robots-Tag`) | Non-indexed URLs are not answer candidates |
| Snippet policy | `nosnippet` or `max-snippet:0` | Google documents these as snippet suppressors |
| Canonical | Canonical points to a different URL | Credit moves to the canonical |
| Answer rendering | Primary answer is absent from initial HTML (CSR-only) | Many answer crawlers do not wait on client render |
| Answer media lock | Key facts exist only in images/video with no text alternative | Passage extractors need text |

Banner copy:

```
CRITICAL: Snippet eligibility gate failed.
Answer Extractability, Question Coverage, Schema, and Evidence scores have limited
practical value until indexability / snippet policy / rendering is fixed.
Failed checks: {list}
```

Partial failures (e.g. one blog template is `noindex`) are High issues, not a site-wide gate.

If Agent Readiness Crawl Policy shows AI crawlers **Disallow** while the user wants AI answers, mention it next to this gate. That is a policy finding, not a `nosnippet` failure.

---

## Evidence labels

Every finding must be labeled:

| Label | Meaning |
|-------|---------|
| **Observed** | Fetched HTML, headers, robots, or schema actually contain this |
| **Inferred** | Reasonable from page type or surrounding content; not proven |
| **Needs verification** | Requires Search Console, analytics, or a tool this audit cannot see |

Do not claim “not in AI Overviews” unless the user supplied measurement data.

---

## Business-type weight adjustments

Apply **after** subagents return raw scores. Only the orchestrator applies these. Subagents report raw scores.

Method:

1. Adjusted = round(raw × (1 + adjustment%))
2. Cap at the sub-dimension maximum
3. Sum sub-dimensions for the dimension total (cap 100)

### SaaS / technology

| Adjustment | Rationale |
|------------|-----------|
| Extractability: Snippet Format Fitness +10% | Comparison tables and numbered setup steps win product queries |
| Question Coverage: Intent Mix +10% | What/how/vs/best-for queries dominate |
| Answer Schema: HowTo +10% | Docs and onboarding pages |

### E-commerce

| Adjustment | Rationale |
|------------|-----------|
| Extractability: Snippet Format Fitness +15% | Spec tables, size lists, comparison charts |
| Question Coverage: Related Questions +10% | Shipping, returns, fit, compatibility |
| Answer Schema: Product/Offer facts +10% | Only if visible on the page |

### Publisher / media

| Adjustment | Rationale |
|------------|-----------|
| Evidence: all sub-dimensions +10% | Authorship and dates are the product |
| Extractability: Direct Answer Lead +10% | News/explainers need the answer in the dek |
| Answer Schema: Article dates +10% | `datePublished` / `dateModified` |

### Local business

| Adjustment | Rationale |
|------------|-----------|
| Question Coverage: Primary Question Ownership +15% | Service + city questions |
| Question Coverage: Related Questions +10% | Hours, parking, pricing, coverage area |
| Evidence: Attribution +10% | NAP consistency is a trust proxy |

### Agency / professional services

| Adjustment | Rationale |
|------------|-----------|
| Evidence: Claim Evidence +15% | Case-study claims need methods and limits |
| Evidence: Attribution +10% | Named practitioners |
| Extractability: Extractable Claims +10% | One-sentence proof points |

Default to **General** (no multipliers) when type is unclear.

---

## Dimension 1: Answer Extractability (0–100)

Highest weight. Can an engine lift a passage and use it as the answer without hallucinating context?

### Direct Answer Lead (25)

| Check | Points | Scoring |
|-------|--------|---------|
| Answer in first ~60 words | 12 | Primary question answered immediately = 12; answered below the first screen of copy = 6; never stated = 0 |
| Inverted pyramid | 7 | Conclusion first, then support = 7; support then conclusion = 3; no conclusion = 0 |
| No promo preamble | 6 | No hero slogan / CTA before the answer = 6; short brand clause then answer = 3; marketing first = 0 |

### Extractable Claims (25)

Practitioner heuristic: engines prefer short, self-contained declarative sentences. The “~18 token / 12–25 word” band is a **heuristic**, not a law.

| Check | Points | Scoring |
|-------|--------|---------|
| Self-contained claims | 10 | Subject names the entity; no unresolved “this/it/they” = 10; mixed = 5; most claims need prior sentences = 0 |
| Length fitness | 8 | ≥3 claims in the 12–25 word band = 8; 1–2 = 4; only long or only fragments = 0 |
| Claim density | 7 | ≥3 extractable claims on the page = 7; 1–2 = 4; none = 0 |

### Snippet Format Fitness (25)

Score the formats the **page type** can honestly support. If a format is not applicable, award **neutral full points** for that row.

| Check | Points | Scoring |
|-------|--------|---------|
| Paragraph candidate | 9 | A 40–60 word definition or direct answer block exists = 9; a usable but too long/short block = 5; none = 0. N/A (pure app UI) = 9 |
| List candidate | 8 | Numbered/bulleted steps or items that answer a how/what-list query = 8; list exists but is decorative = 3; needed but missing = 0. N/A = 8 |
| Table candidate | 8 | Comparison, specs, pricing, or vs-table with headers = 8; pseudo-table in prose = 3; needed but missing = 0. N/A = 8 |

### Passage Integrity (25)

| Check | Points | Scoring |
|-------|--------|---------|
| Entity naming in answer blocks | 8 | Product/brand/place named in the answer sentence = 8; mixed pronouns = 4; pronoun-only answers = 0 |
| Hedge density in answer blocks | 9 | Hedge words / answer-block words: <0.5% = 9; 0.5–1% = 6; 1–2% = 3; >2% = 0. See `aeo-fix-answers` hedge dictionary |
| Heading–answer alignment | 8 | Question or definition H2/H3 followed by a direct first-sentence answer = 8; answer later in the section = 4; heading does not match body = 0 |

---

## Dimension 2: Question Coverage (0–100)

Does this URL own a real question, and does it cover likely follow-ups without stuffing?

### Primary Question Ownership (30)

| Check | Points | Scoring |
|-------|--------|---------|
| Single primary question | 10 | One clear question the page answers = 10; two competing primaries = 5; topic soup = 0 |
| Title / H1 form | 10 | Question or “X is…” definition form = 10; descriptive but not query-shaped = 5; branded slogan only = 0 |
| URL / slug alignment | 10 | Slug restates the query (e.g. `/what-is-x`, `/x-vs-y`) = 10; loosely related = 5; unrelated or hashed SPA = 0 |

### Related Questions (30)

| Check | Points | Scoring |
|-------|--------|---------|
| Genuine FAQ count | 12 | 5–15 real questions a customer would ask = 12; 1–4 = 6; 0 = 0; **>20 thin or repetitive FAQs = 4** (stuffing penalty) |
| Answer quality | 10 | Most answers 30–60 words, first sentence is the answer = 10; too long or buried = 5; one-word or sales-only = 0 |
| Persistent fragment IDs | 8 | Stable `#faq-…` (or equivalent) on each Q = 8; some = 4; none = 0 |

### Intent Mix (20)

Award only where the site/page type should cover that intent. N/A = full points for that cell.

| Check | Points | Scoring |
|-------|--------|---------|
| Definition / what-is | 5 | Present = 5; N/A = 5; missing where expected = 0 |
| How-to / procedural | 5 | Present = 5; N/A = 5; missing where expected = 0 |
| Comparison / vs | 5 | Present = 5; N/A = 5; missing where expected = 0 |
| Decision / best-for | 5 | Present = 5; N/A = 5; missing where expected = 0 |

### Follow-up Completeness (20)

| Check | Points | Scoring |
|-------|--------|---------|
| On-page follow-ups | 10 | Obvious next questions answered on the same URL = 10; partial = 5; dead-end = 0 |
| Dedicated answer links | 10 | Internal links to focused answer URLs = 10; generic nav only = 3; none = 0 |

---

## Dimension 3: Answer Schema (0–100)

Structured data that maps questions to answers. Facts in JSON-LD must be visible on the page.

### Answer Types (40)

| Check | Points | Scoring |
|-------|--------|---------|
| FAQPage | 14 | Valid FAQPage, ≥3 Qs, answers match visible FAQ = 14; 1–2 Qs or minor mismatch = 8; invalid = 3; missing where FAQ exists = 0; no FAQ content = 14 (neutral) |
| HowTo | 10 | Valid HowTo on a procedural page = 10; incomplete = 5; missing where steps exist = 0; no how-to content = 10 (neutral) |
| QAPage | 8 | Valid on Q&A/support threads = 8; missing there = 0; not a Q&A page = 8 (neutral) |
| Speakable or answer selectors | 8 | `speakable` CSS selectors **or** obvious answer IDs referenced in schema = 8; missing = 0. Do not claim Google Assistant eligibility unless the publisher type fits current Google docs |

**Google FAQ rich results:** since 2023, FAQ rich results are limited to specific site types. Still score FAQPage for extraction/parity. Never promise a visual FAQ rich result.

### Entity and Term (25)

| Check | Points | Scoring |
|-------|--------|---------|
| DefinedTerm / DefinedTermSet | 8 | Key glossary terms marked = 8; one term = 4; none = 0. Neutral 8 if the page has no definitional terms |
| Organization or WebSite | 9 | Present with name + url = 9; partial = 4; missing = 0 |
| `WebPage.mainEntity` | 8 | Points at the FAQPage, HowTo, Article, or primary entity = 8; WebPage without mainEntity = 3; none = 0 |

### Parity and Quality (35)

| Check | Points | Scoring |
|-------|--------|---------|
| Visible / schema parity | 12 | Every schema Q, price, date, author, and rating is on the page = 12; minor extras = 6; hidden or invented FAQs/reviews = 0 |
| JSON-LD validity | 10 | Parses, no conflicting duplicates = 10; minor errors = 5; broken or only microdata = 2 |
| Dates in schema | 8 | `datePublished` and `dateModified` where the page is dated = 8; published only = 4; missing on dated content = 0; N/A = 8 |
| No fabricated nodes | 5 | No fake AggregateRating, offers, or authors = 5; any fabrication = 0 |

---

## Dimension 4: Evidence & Freshness (0–100)

Would an engine be justified in treating this as a trustworthy answer?

### Claim Evidence (35)

| Check | Points | Scoring |
|-------|--------|---------|
| Named sources | 12 | Major claims cite a named source (and URL when public) = 12; some claims sourced = 6; none = 0 |
| Methodology | 10 | How the number was produced is stated = 10; vague “studies show” = 3; none = 0. Neutral 10 if the page makes no quantitative claims |
| Limitations | 8 | Scope, sample, or caveats stated = 8; none on a claims-heavy page = 0; N/A = 8 |
| First-party signal | 5 | Original data, benchmark, or firsthand method = 5; only restated third-party stats = 2; no data = 0 |

*Research note: Aggarwal et al. (2023) reported higher generative-engine visibility for pages that added statistics and quotations. That is a GEO-study result used here as supporting evidence for the Evidence dimension, not as an AEO ranking factor.*

### Freshness (35)

| Check | Points | Scoring |
|-------|--------|---------|
| Visible last-updated | 10 | Human-readable updated date = 10; published date only = 5; none = 0 |
| `dateModified` | 8 | Present and consistent with visible date = 8; schema-only = 4; conflict = 1; missing = 0 |
| Data timestamps | 10 | Stats have “as of …” or collection dates = 10; some = 5; undated stats = 0; no stats = 10 (neutral) |
| Recency | 7 | Material update within 12 months (Observed) = 7; 12–24 months = 4; older or unknown = 1 |

Do not treat a CDN `Last-Modified` header as a content freshness signal by itself.

### Attribution (30)

| Check | Points | Scoring |
|-------|--------|---------|
| Named author + credentials | 12 | Name and role/org (or editorial masthead) = 12; name only = 6; anonymous = 0. Org-authored pages may use Organization in place of Person |
| Visible byline | 8 | Author is in the HTML body, not only JSON-LD = 8; schema-only = 3; none = 0 |
| Accountability surface | 10 | Contact, about, or editorial-policy link = 10; generic footer email = 4; none = 0 |

---

## Companion score: Agent Readiness (0–100)

Not part of `AEO Score`. Formula, N/A rules, and check tables live in [`agent-readiness.md`](agent-readiness.md) (SSOT).

```
Agent Readiness = Crawl Policy (30) + Agent Content Access (25)
                + Discovery Surfaces (25) + Auth & Protocols (20)
```

| Block | Max | Always scored |
|-------|-----|----------------|
| Crawl Policy | 30 | robots.txt, sitemap, explicit AI User-agents, Content-Signal |
| Agent Content Access | 25 | `Accept: text/markdown`, token headers, `Vary` |
| Discovery Surfaces | 25 | Link headers, RFC 9727 catalog, A2A card, skills index (N/A if no API/agent) |
| Auth & Protocols | 20 | auth.md, OAuth/OIDC, RFC 9728, MCP card, WebMCP, DNS-AID, Web Bot Auth (N/A unless those products exist) |

Use the same A–F bands as AEO. Issues use `dimension: agent_readiness`. Point impact does not move the AEO composite.

Launch `references/agents/aeo-agents.md` in parallel with the four AEO subagents.

---

## Issue priority

| Priority | Composite point impact (estimated) | Typical examples |
|----------|------------------------------------|------------------|
| **Critical** | >15 or gate failure | `nosnippet`, `noindex`, answers only in JS, hidden FAQ schema |
| **High** | 8–15 | No direct-answer lead, no FAQ on a question page, undated claims |
| **Medium** | 3–7 | Missing fragment IDs, weak tables, author name without credentials |
| **Low** | 1–2 | Minor heading skips, extra hedge words outside answer blocks |

Point impact is estimated from the rubric (points left on the table), not from live traffic.

---

## Issue object (required fields)

```
- id
- dimension
- sub_dimension
- priority
- points_at_stake
- evidence_label (Observed | Inferred | Needs verification)
- evidence (quote, header, or URL)
- fix
- verify
```

---

## Machine-readable report footer

Every audit, compare-site block, and monitor report MUST end with:

```
<!-- AEO-AUDIT-META
scoring_model: v1.1
url: {url}
date: {YYYY-MM-DD}
business_type: {type}
aeo_score: {total}
grade: {grade}
extractability: {e}
question_coverage: {q}
answer_schema: {s}
evidence: {v}
gate_failed: {true|false}
agent_readiness: {ar}
agent_readiness_grade: {ar_grade}
AEO-AUDIT-META -->
```

`aeo-monitor` parses this block. Do not rename fields. v1 baselines omit `agent_readiness`; treat that field as missing, not zero.
