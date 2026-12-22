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
| Cloud functions | **180 AWS Lambda functions** behind **48 APIs** (down from 218 and 164 after a clean-up in December 2026) |
| Scheduled jobs | 90 |
| Keyword volumes stored | **1.3M**, so repeat lookups cost nothing |
| Staff active | **58** in the 30 days to 11 December 2026 |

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
  EB[EventBridge: 90 schedules] --> L
  SSM[SSM Parameter Store<br/>secrets] -.-> L
```

## AI search visibility (GEO)

Clients increasingly ask "does ChatGPT recommend us?". I built tools that answer that:

- **AI Mentions:** asks the same buying questions of **six AI engines** (including ChatGPT, Perplexity, Copilot and Google AI Overviews), grades each answer with an LLM for whether the brand appears, its sentiment and who else is named, and ranks the client against the competitors the answers themselves surface.
- **GEO campaigns:** tracks those answers over time; built so the agency could drop a paid third-party tool.

## Decisions worth explaining

- **Cost is designed in, not checked later.** DataForSEO bills per 10 results, so a depth-100 rank check costs 10× the headline price. Depth and frequency are chosen per job, results are cached (backlinks 7 days, keyword volumes kept permanently), and an hourly watch alerts when the prepaid balance runs out.
- **One shared auth layer** (a Lambda layer) identifies callers and records who called what, so a single person's or tool's usage can be traced and costed.
- **Secrets in SSM Parameter Store**, loaded when a function starts. After a security audit I moved most functions' secrets there from environment variables.
- **One gateway instead of an API per tool.** Every tool used to have its own API, each needing its own firewall. Most now sit behind one shared gateway, so AWS WAF protects that, sign-in, the work app and the web front ends, and the older APIs still in use are rate-limited. Uploaded files are scanned for malware.
- **Access by team:** each team (SEO, paid media, social, client success, BD) sees only the tools it needs.

## Things that went wrong, and what I changed

- **Old spreadsheet scripts re-bought the same data on every recalculation** ($119 in one day). I traced all 207 of the team's scripts, moved their credentials to a secure store and added caching.
- **When a prepaid vendor balance hit zero**, users saw a generic "tool failed". Failures caused by a provider being down are now reported as "on our side", aren't charged, and file an alert automatically.
- **The platform had collected dead weight.** A review found 40 functions with no calls in 90 days, and moving tools to the shared gateway left 79 old APIs idle. I archived and deleted them. AWS was about to charge for WAF per protected API, so deleting those 79 and rate-limiting the few left over instead took the expected bill from about $774 a month to $22.
- **Deleting an API by its traffic alone missed a caller.** One deployed function still pointed at some of the deleted APIs but had not called them lately. I fixed it the same day. The lesson: search the code of every deployed function for an API before removing it.
- **Every cold start was recompiling the code.** The Python functions shipped without compiled bytecode, so the largest took 6.4 s and 885 MB just to import. Compiling at deploy time cut that import to 0.2 s and 87 MB.

## Result

Staff work from one place instead of a dozen tabs, every vendor call is costed, and the same engine now also runs as a self-serve product for outside customers.
