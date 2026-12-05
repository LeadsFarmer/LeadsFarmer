<p align="center">
  <a href="https://leads-farmer.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/leads-farmer-logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/leads-farmer-logo-light.svg">
      <img src="assets/leads-farmer-logo-light.svg" alt="Leads Farmer" width="320">
    </picture>
  </a>
</p>

# Hi, I'm Hichem 👋

**Founder & builder · AI-powered products, autonomous agents and business infrastructure**

I build software that turns AI capabilities into practical, commercially useful products. I'm the founder of [Leads Farmer](https://leads-farmer.com) and the builder behind [ScaleMesh](https://scalemesh.org), a technology studio focused on software, automation and new digital businesses.

Based in France, building with a global mindset.

[Leads Farmer](https://leads-farmer.com) · [ScaleMesh](https://scalemesh.org) · [X / @hichemr89](https://x.com/hichemr89)

---

## What I'm building

### [Leads Farmer](https://leads-farmer.com) — AI-powered B2B lead intelligence

A commercial SaaS platform designed to connect businesses with relevant opportunities through AI, data enrichment and supplier infrastructure.

| Product | Focus |
| --- | --- |
| **AVA** | AI-assisted outbound prospecting and commercial workflows |
| **Sonar** | Business signal discovery and monitoring |
| **Scout** | Prospect research and contact enrichment |
| **Link** | Buyer search mandates and supplier matching |
| **Horizon** | Supplier-side lead distribution infrastructure |

My work spans product strategy, application development, data pipelines, agent orchestration, API integrations, payments and operational tooling.

### [ScaleMesh](https://scalemesh.org) — We build what comes next.

A technology studio exploring and building products at the intersection of AI, commerce and automation.

Current areas of exploration:

- **[ParseFloe](https://github.com/LeadsFarmer/parsefloe)** — open-source document conversion and local OCR in the browser, plus self-hosted Cloudflare Workers using WebAssembly.
- **Agentic workflows** — tool-enabled AI agents, Model Context Protocol (MCP) integrations and workflow automation.
- **Commerce infrastructure** — headless storefronts, payments, fulfillment and analytics integrations.
- **Formal reasoning** — experiments with Lean 4 and machine-verifiable mathematics.

## Open-source work

### [ParseFloe](https://github.com/LeadsFarmer/parsefloe)

An MIT-licensed multi-engine document processing project with a live, free browser converter and self-hostable Cloudflare Workers. [Try ParseFloe Online](https://leadsfarmer.github.io/parsefloe/online/) — no account, conversion API, or document upload required.

- Smart Router selects AnyDoc, Docling.rs, LiteParse or local OCR using PDF inspection and parser fallbacks; decisions and warnings are recorded in JSON.
- [Reproducible browser benchmarks](https://leadsfarmer.github.io/parsefloe/benchmarks/) publish a downloadable seven-document synthetic corpus, reference-based text error rates, table-content checks and measured latency across five modes. In the first [CI run](https://github.com/LeadsFarmer/parsefloe/actions/runs/47555387037), Smart Router completed all 21 automatic trials with zero normalized word errors on this small corpus; this is not a general accuracy claim.
- [Smart Router v2 validation](https://github.com/LeadsFarmer/parsefloe/blob/main/docs/router-v2.md) compares a frozen v1 build, AnyDoc and v2 on two disjoint 20-page DP-Bench samples. On the fixed holdout, v2 achieved 90.55% versus v1 82.07% and AnyDoc 86.77% on the project-specific normalized text metric, with no paired regression against v1 in this sample. These are bounded diagnostic results, not official DP-Bench scores.
- Original v1 [DP-Bench pilot](https://leadsfarmer.github.io/parsefloe/benchmarks/external/) with 100 measured conversions on 20 fixed pages. The [metrics-only report](https://github.com/LeadsFarmer/parsefloe/blob/main/docs/benchmarks/external/report.json) records strengths and regressions, including Smart Router's 92.42% versus AnyDoc's 93.18% on the project-specific normalized reference-text metric (not official DP-Bench scores).
- [ParseFloe MCP v0.2.0](https://github.com/LeadsFarmer/parsefloe/releases/tag/mcp-v0.2.0) exposes six local, read-only document tools to compatible AI agents using stdio. Shared Smart Router v2, pinned WASM parsers and local OCR assets passed actual protocol tests with networking disabled, including extracted npm and MCPB packages on Linux. No shared conversion server; AI hosts may transmit extracted text to their configured model provider.
- Reference-free extraction quality indicators, a conservative quality guard, and selectable multi-engine comparisons with local timing and word-overlap diagnostics. Scores are heuristic, not verified accuracy.
- Browser-based WebAssembly processing of up to 20 files / 200 MiB per batch (50 MiB per file), with sequential conversion, individual results and ZIP exports including a manifest.
- International browser interface in eight languages (including Arabic RTL), with live switching, browser language detection, and 35 generated localized static tool pages with canonical/hreflang links. Localization works offline and preserves documents and results. [Internationalization guide](https://github.com/LeadsFarmer/parsefloe/blob/main/docs/i18n.md).
- Experimental local OCR with 17 language models and combinations of two (up to 20 scanned PDF pages). Browser smoke tests completed conversions in all 17 languages; recognition quality varies by script. [Language catalog and limitations](https://github.com/LeadsFarmer/parsefloe/blob/main/docs/ocr-languages.md).
- Installable browser PWA with an opt-in offline asset pack; Chromium tests verify PDF, Docling CSV and English OCR with networking disabled. Docling uses the lightweight text-layer/Office converter, not its advanced layout models.
- Independent Cloudflare Workers with deployment buttons, authenticated APIs and a reproducible benchmark; Worker OCR is not implemented.
- Automated Chromium tests verify native PDF and CSV conversion (including Docling.rs), OCR smoke tests in all 17 languages, bilingual conversion, automatic routing, mixed-file batches, ZIP contents, file-size checks and network restrictions before static-site deployment.

[Source code](https://github.com/LeadsFarmer/parsefloe) · [Live website](https://leadsfarmer.github.io/parsefloe/) · [Deployment guide](https://github.com/LeadsFarmer/parsefloe/blob/main/docs/deploy.md). Contributions are welcome.

## Selected work

| Project | Area |
| --- | --- |
| [Leads Farmer](https://leads-farmer.com) | B2B SaaS, AI agents and lead intelligence |
| [ScaleMesh](https://scalemesh.org) | Technology studio and product portfolio |
| [ParseFloe Online](https://leadsfarmer.github.io/parsefloe/online/) | Open-source, on-device document orchestration, batch conversion and experimental OCR |
| [Crown Sport Nutrition France](https://crownnutrition.fr) | E-commerce implementation and integrations |

Much of my commercial development takes place in private repositories. Public websites and open-source repositories are entry points to the products and projects I work on.

## Technologies I work with

**AI & agents** — LLM APIs, MCP, structured outputs, retrieval and agent orchestration

**Applications** — TypeScript, JavaScript, React, Next.js, Astro, Node.js

**Infrastructure & data** — PostgreSQL, Supabase, Cloudflare Workers, Railway, GitHub Actions

**Commerce & operations** — Medusa, Stripe, Sanity, PostHog, Resend

## What interests me next

- Building reliable AI agents that can research, reason and act across real software systems.
- Turning real-time market signals into actionable business intelligence.
- Exploring multimodal AI for document understanding and content production.
- Evaluating new models for agentic coding, tool use, reasoning, latency and cost in real-world workflows.

I believe the most interesting AI products are not just demos: they solve real problems and keep working after deployment.

---

**Let's build something useful.**

[Website — Leads Farmer](https://leads-farmer.com) · [Website — ScaleMesh](https://scalemesh.org) · [Follow on X](https://x.com/hichemr89)
