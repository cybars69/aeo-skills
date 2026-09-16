# Research foundation

This file lists sources the AEO scoring model draws on. It is not a literature review. Skills must cite these classes of evidence honestly and must **not** invent additional percentages.

## Peer-reviewed / academic

| Source | What we take from it | What we do not claim |
|--------|----------------------|----------------------|
| Aggarwal et al., 2023. *GEO: Generative Engine Optimization*. Princeton / Georgia Tech. | Content treatments (citations, statistics, quotations) can change visibility in generative engines; reported lifts include ~115–415% for some methods, ~30% for statistics, ~41% for quotations. | That those percentages apply to Google featured snippets or AI Overviews. The paper studies generative engines, not classic SERP snippets. |

## Platform documentation (verify live)

| Topic | Why it is in the model |
|-------|------------------------|
| [Google robots meta tags](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) | `noindex`, `nosnippet`, `max-snippet` change snippet eligibility. |
| [Google structured data intro](https://developers.google.com/search/docs/appearance/structured-data) | JSON-LD is the recommended format; content must match markup. |
| [FAQ rich result changes (Aug 2023)](https://developers.google.com/search/blog/2023/08/howto-faq-changes) | Do not promise FAQ rich results for ineligible site types. FAQ *content* can still help answer extraction. |
| [HowTo structured data](https://developers.google.com/search/docs/appearance/structured-data/how-to) | HowTo eligibility and required properties change; re-check before promising rich results. |
| Schema.org [`FAQPage`](https://schema.org/FAQPage), [`HowTo`](https://schema.org/HowTo), [`QAPage`](https://schema.org/QAPage), [`DefinedTerm`](https://schema.org/DefinedTerm), [`speakable`](https://schema.org/speakable) | Type contracts for answer mapping. |

## Agent discovery (companion score)

Check tables and recs: [`agent-readiness.md`](agent-readiness.md). Re-fetch these when eligibility changes.

| Source | Use |
|--------|-----|
| [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309) | `robots.txt` |
| [Sitemaps protocol](https://www.sitemaps.org/protocol.html) | XML sitemap |
| [RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) | `Link` headers |
| [RFC 9727](https://www.rfc-editor.org/rfc/rfc9727) | `/.well-known/api-catalog`, `application/linkset+json` |
| [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) / [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html) | AS metadata |
| [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) | Protected resource metadata |
| [Content Signals](https://contentsignals.org/) | `ai-train` / `search` / `ai-input` in robots.txt |
| [AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) | Dashboard robots + AI bot policy |
| [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) | `Accept: text/markdown` |
| [Is It Agent Ready skills](https://isitagentready.com/.well-known/agent-skills/ai-rules/SKILL.md) | Explicit AI User-agent list and scanner keys |
| [A2A Agent Discovery](https://a2a-protocol.org/latest/topics/agent-discovery/) | `/.well-known/agent-card.json` |
| [Agent Skills Discovery RFC](https://github.com/cloudflare/agent-skills-discovery-rfc) v0.2.0 | `/.well-known/agent-skills/index.json` |
| [WebMCP](https://webmachinelearning.github.io/webmcp/) | `navigator.modelContext.registerTool` |
| [Chrome WebMCP EPP](https://developer.chrome.com/blog/webmcp-epp) | Early-preview status; do not claim shipping Chrome support |
| [Web Bot Auth (Cloudflare)](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/) | JWKS directory + request signatures |
| [SEP-1649](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1649) / [SEP-2127](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127) | MCP server cards (experimental paths) |

Is It Agent Ready (`POST https://isitagentready.com/api/scan`) is optional corroboration. First-party fetches win on conflict.

## Industry measurement (use as context, not as our score)

| Source class | Use |
|--------------|-----|
| SparkToro / similar zero-click studies | Context: many searches end without a click, so winning the on-SERP answer matters. |
| Vendor snippet studies (Ahrefs, Semrush, etc.) | Optional corroboration when the user supplies a report. Do not hard-code their unpublished numbers into the rubric. |

## Practitioner heuristics (labeled as such)

These are operational defaults used by AEO practitioners. They are **not** peer-reviewed constants:

- Self-contained answer sentences in a roughly 12–25 word / ~18 token band
- FAQ answers in a roughly 30–60 word band with the answer in sentence one
- One primary question per URL
- Visible “last updated” plus `dateModified`

If a heuristic conflicts with page intent (legal disclaimers, poetry, documentation API refs), skip it and say why.

## Hygiene rules for agents using this skill

1. Prefer primary docs over blog roundups.
2. Re-fetch Google Search Central URLs when making eligibility claims.
3. Separate GEO-study statistics from AEO snippet behavior.
4. Never pad reports with unsourced “studies show” percentages.
