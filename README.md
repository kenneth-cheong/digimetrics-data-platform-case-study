# DigiMetrics: an SEO, AI-search and marketing data platform on serverless AWS

> Case study. The code is private (it belongs to my employer); this page describes what I built and how.

**Role:** architect and main engineer · **When:** 2025–2026 · **Stack:** Python and Node.js on AWS Lambda, API Gateway, MongoDB, DynamoDB, S3, CloudFront, EventBridge, AWS WAF, SSM Parameter Store, GitHub Actions

## The problem

An SEO and digital agency's work depends on data spread across a dozen vendors: rank trackers, backlink indexes, Search Console, GA4, ad platforms and, more and more, what AI assistants say about a brand. Staff copied numbers between tabs and spreadsheets, each vendor was paid for separately, and nobody could see one client's whole picture.

## What I built

One platform the agency's staff use every day: 100+ tools for SEO, AI search, content, paid media and reporting, all reading from shared data.

| | |
|---|---|
| Data sources | **9**: DataForSEO, Ahrefs, Google Search Console, GA4, Google Ads, Meta, LinkedIn, TikTok, Apify |
| Cloud functions | **218 AWS Lambda functions** behind **164 APIs** |
| Scheduled jobs | 94 |
| Keyword volumes stored | **1.3M**, so repeat lookups cost nothing |
| Staff active | **63 a month** |

```mermaid
flowchart TB
  U[Staff web app<br/>100+ tools] -->|HTTPS| W[AWS WAF]
  W --> G[API Gateway]
  G --> A[Auth layer<br/>Google sign-in, per-team tool access]
  A --> L[Lambda functions<br/>Python 3.13 / Node.js]
  L --> V1[DataForSEO / Ahrefs<br/>SERPs, backlinks, keywords]
  L --> V2[Google: Search Console,<br/>GA4, Ads]
  L --> V3[Meta, LinkedIn, TikTok,<br/>Apify]
  L --> AI[LLMs: Claude, DeepSeek,<br/>OpenAI, Gemini]
  L --> DB[(MongoDB + DynamoDB<br/>caches and history)]
  L --> S3[(S3)]
  EB[EventBridge: 94 schedules] --> L
  SSM[SSM Parameter Store<br/>all secrets] -.-> L
```

## AI search visibility (GEO)

Clients increasingly ask "does ChatGPT recommend us?". I built tools that answer that:

- **AI Mentions:** asks the same buying questions of **six AI engines** (including ChatGPT, Perplexity, Copilot and Google AI Overviews), grades each answer with an LLM for whether the brand appears, its sentiment and who else is named, and ranks the client against the competitors the answers themselves surface.
- **GEO campaigns:** tracks those answers over time; built so the agency could drop a paid third-party tool.

## Decisions worth explaining

- **Cost is designed in, not checked later.** DataForSEO bills per 10 results, so a depth-100 rank check costs 10× the headline price. Depth and frequency are chosen per job, results are cached (backlinks 7 days, keyword volumes kept permanently), and an hourly watch alerts when the prepaid balance runs out.
- **One shared auth layer** (a Lambda layer) checks every request's identity and records who called what, so a single person's or tool's usage can be traced and costed.
- **Secrets live only in SSM Parameter Store**, loaded when a function starts; none are in environment variables or code. I moved every function over after a security audit.
- **AWS WAF** in front of every API and app, plus malware scanning on uploaded files.
- **Access by team:** each team (SEO, paid media, social, client success, BD) sees only the tools it needs.

## Things that went wrong, and what I changed

- **Old spreadsheet scripts re-bought the same data on every recalculation** ($119 in one day). I traced all 207 of the team's scripts, moved their credentials to a secure store and added caching.
- **When a prepaid vendor balance hit zero**, users saw a generic "tool failed". Failures caused by a provider being down are now reported as "on our side", aren't charged, and file an alert automatically.

## Result

Staff work from one place instead of a dozen tabs, every vendor call is costed, and the same engine now also runs as a self-serve product for outside customers.
