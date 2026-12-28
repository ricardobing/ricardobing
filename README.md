<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.webp">
  <img src="assets/header-light.webp" alt="Ricardo Brossard. Artificial intelligence that works inside your business. AI Engineer, Full Stack Developer. Open to remote roles, Argentina, UTC-3." width="100%">
</picture>

[![Portfolio](https://img.shields.io/badge/Portfolio-ricardobrossard.com-1D1E22?style=flat-square&logo=googlechrome&logoColor=white)](https://ricardobrossard.com/en/portfolio/)
[![Blog](https://img.shields.io/badge/Blog-articles-C8341F?style=flat-square&logo=rss&logoColor=white)](https://ricardobrossard.com/en/blog/)
[![CV](https://img.shields.io/badge/CV-PDF-6B7280?style=flat-square&logo=readthedocs&logoColor=white)](https://ricardobrossard.com/cv/Ricardo-Brossard-CV-EN.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ricardo--brossard-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/ricardo-brossard)
[![Email](https://img.shields.io/badge/Email-info%40ricardobrossard.com-EA4335?style=flat-square&logo=maildotru&logoColor=white)](mailto:info@ricardobrossard.com)

**English** · [Español](README.es.md)

</div>

I build systems that take manual work off a business: inquiries that arrive already sorted, WhatsApp orders that come in at the right price, property valuations ready in minutes. I work directly with the owner, from the first conversation to the support after launch.

| 3,500+ | 1 to 2 min | 1,203 |
| :---: | :---: | :---: |
| inquiries handled with no manual entry, at a real estate agency | per property valuation, instead of an hour or more | simulated conversations to test an AI that takes orders |

## Featured work

<p align="center">
<a href="#lexinton-crm"><img src="assets/card-crm.webp" alt="CRM Lexinton. Live, real estate agency. 3,500+ inquiries with no manual entry." width="360"></a>
<a href="#zizu"><img src="assets/card-zizu.webp" alt="Zizu. Live, delivery platform. 4 screens, one order updating live." width="360"></a>
<a href="#kontaktu"><img src="assets/card-kontaktu.webp" alt="Kontaktu.ai. Delivered, Spanish startup. 18 tools an AI agent can ask for." width="360"></a>
<a href="#tomanota"><img src="assets/card-tomanota.webp" alt="TomaNota. Live, own product. 0 prices made up by the AI: the server sets them." width="360"></a>
<a href="#tasador-rag"><img src="assets/card-tasador.webp" alt="Tasador. Public code, real data. 1 to 2 minutes per valuation, instead of an hour or more." width="360"></a>
</p>

---

<a id="lexinton-crm"></a>
## CRM Lexinton · every inquiry in one system

**Real estate agency in Buenos Aires · Live since May 2026 · 10 users** · [panel.lexinton.com.ar](https://panel.lexinton.com.ar) · [Case study](https://ricardobrossard.com/en/projects/crm-lexinton/)

<img src="assets/crm-case.gif" alt="CRM Lexinton in motion: inquiries arrive on their own from the listing portals, each one with its property and its agent; a viewing is booked in the agent's Google Calendar; when the client replies on WhatsApp, the automated messages go quiet; and the dashboard shows how fast the team replies" width="100%">

Someone had to copy every inquiry into a spreadsheet by hand. Now they all land in one system on their own: linked to the property they ask about, assigned to the right agent and followed up from there, WhatsApp included.

> **3,500+ inquiries · 98% of last month's portal leads linked to their property automatically · 6 intake channels**

`Next.js 14` `TypeScript` `Supabase` `WhatsApp Cloud API` `Tokko Broker API` `Google Calendar API`

<details>
<summary><b>Technical details</b></summary>
<br>

- **6 intake channels, zero manual entry.** The inbox is read every 15 minutes. Each inquiry is matched to its portal, repeat contacts are detected (also when the same lead arrives from the portal and again through Tokko), and the lead is linked to its property by listing code or, failing that, by address.
- **Tokko Broker integration.** Read-only mirror of the agency's listings, prices, developments and agents. The same inventory feeds the agency's website, which I also built: [lexinton.com.ar](https://lexinton.com.ar), with 177 pre-generated pages and a 100/100 SEO score.
- **WhatsApp on Meta's official Cloud API.** Every conversation sticks to the client's record. Signed webhooks, sends queued in PostgreSQL, 24-hour window handled with 9 approved templates.
- **Automations that know when to stop.** 7 follow-up flows, configurable without touching code, that cancel themselves the moment the client replies.
- **Google Calendar per agent** for visits, and a dashboard where the owner sees the business in numbers for the first time.
- **In numbers:** 207 valuations, 186 visits, 6,805 audited status changes, 100 unit + 33 E2E tests.

**Full stack:** Next.js 14 · TypeScript · Supabase (PostgreSQL, RLS, Realtime, Edge Functions) · Tokko Broker API · WhatsApp Cloud API · Gmail API · Google Calendar API · Vitest · Playwright · Vercel

</details>

---

<a id="zizu"></a>
## Zizu · delivery for every shop in a city, with online payments

**Client in Argentina · Live in production** · [zizu.com.ar](https://zizu.com.ar) · [Case study](https://ricardobrossard.com/en/projects/zizu/)

<img src="assets/zizu-case.gif" alt="Zizu in motion: one order goes through the real screens; the customer orders, the shop accepts it, the courier takes it and the customer follows it live" width="100%">

In small cities, shops take orders by phone and WhatsApp, with nothing to coordinate customer, shop and courier. On Zizu each of them has their own screen and they all watch the same order move, live. I built it from scratch, end to end.

> **4 roles, one live order · 209 automated tests on every change · 4 stages delivered and billed**

`React 18` `TypeScript` `Supabase` `Mercado Pago` `Playwright`

<details>
<summary><b>Technical details</b></summary>
<br>

- **Money that can't be corrupted.** Mercado Pago end to end: checkout, chargebacks, refunds and commissions, plus cash. Every payment is confirmed server to server through a signed, idempotent webhook. The payment ledger is append-only, protected by triggers, and can't be edited even with direct database access.
- **Rules live in the database, not the UI.** Row Level Security on all 30 tables and order state transitions enforced server-side, so each role can only make its own moves.
- **Atomic order assignment.** If two couriers tap "Take" at the same time, exactly one wins. This is verified by a real concurrency test.
- **Real time and installable.** Supabase Realtime across the four areas, an installable PWA, and code-splitting by role.
- **Tested like production.** 152 E2E + 57 unit tests against a production-identical environment, and 118 versioned migrations.

**Full stack:** React 18 · Vite · TypeScript · Supabase (PostgreSQL, RLS, Realtime, Edge Functions, pg_cron) · Mercado Pago · TanStack Query · Zustand · Playwright · GitHub Actions · Vercel

</details>

---

<a id="kontaktu"></a>
## Kontaktu.ai · the foundation for AI agents that answer calls and WhatsApp

**Spanish startup, AI agents for real estate agencies · Specification and database delivered** · [Case study](https://ricardobrossard.com/en/projects/kontaktu/) · [One call, step by step](https://ricardobrossard.com/en/blog/what-your-system-needs-for-ai-agents/)

<img src="assets/kontaktu-case.gif" alt="One call to a real estate agency, from the inside: Nora asks to see an apartment, the agent asks the system, which says it was reserved that afternoon; the agent offers another one and books the viewing; when the call ends, another AI finds that the agent said utilities were included when the record doesn't say so, and a person decides what to fix" width="100%">

An AI agent can sound perfect on the phone and still book a viewing for an apartment that's already taken. For the new version of a platform that already has agents in production, I defined what an agent can do, what it can see, when a person takes over and how its work is checked. I also built the database underneath.

> **18 tools for the agent · 1,389 scenarios for the AI layer · a call's context in 81 ms, down from 568**

`PostgreSQL` `tool calling` `evals` `OpenSpec` `TypeScript`

<details>
<summary><b>Technical details</b></summary>
<br>

- **The agent asks, the system decides.** A catalog of 18 tools, agreed with the developer in charge of the voice and the AI engine. Every request is applied, or rejected with the reason, so the agent can offer something else.
- **Every conversation gets reviewed.** When it ends, another AI acts as the judge: whether it solved the request, made anything up or should have handed off. A person decides what to fix, and the case stays as a test.
- **Every detail keeps its source.** The customer said it, the AI inferred it or a person entered it. The database rejects a detail with no source, and earlier values are kept.
- **No agency sees another one's data.** PostgreSQL enforces it with Row Level Security: if the code misses a filter, the query still returns only that agency's rows.
- **Security that doesn't keep a caller waiting.** With 4.7 GB of data, loading the context for a call took 568 ms. I found the cause in how the security rules were evaluated and brought it down to 81 ms.
- **In numbers:** 2,732 requirements, 6,782 scenarios, a 186-table data model and about 1,270 database tests.

**Full stack:** PostgreSQL (RLS, PL/pgSQL) · tool calling · evals (LLM-as-judge) · MCP · OpenSpec · XState · Node.js · TypeScript

</details>

---

<a id="tomanota"></a>
## TomaNota · an AI assistant that takes orders on WhatsApp

**Own product · Live** · [tomanota.lat](https://tomanota.lat) · [Try the demo, no sign-up](https://app.tomanota.lat/probar) · [Case study](https://ricardobrossard.com/en/projects/tomanota/)

<img src="assets/tomanota-case.gif" alt="TomaNota in motion: orders from WhatsApp, the QR menu and the counter reach the same board, each with its source label, at the same price" width="100%">

At peak hours, the neighborhood pizzeria leaves messages unanswered and jots orders on paper, with mistakes. TomaNota answers that WhatsApp like a person would, builds the order with the menu's real prices and drops it on the shop's board once the customer confirms.

> **900+ automated tests · 1,203 simulated conversations against the real model · 3 ways in, one board**

`Node.js 22` `TypeScript` `Fastify` `Vercel AI SDK` `Supabase` `Redis` `WhatsApp Cloud API`

<details>
<summary><b>Technical details</b></summary>
<br>

- **The model can't get the money wrong.** It works through 8 tools with closed parameters: it emits product ids and quantities, and the server computes every price and total. No order exists until the customer taps *Confirm*. Anything that isn't on the menu doesn't get promised.
- **Deterministic guards before the model.** Messages are processed in order per chat, duplicates are discarded in Redis and in the database, the bot goes silent when the owner writes, and bot-to-bot loops are cut off. A rules engine takes over if the model fails.
- **Built for real stores.** Sizes, extras with min and max, nicknames ("muza"), half-and-half with its own price, and sale by weight. Delivery zones are inferred from the address: 17 of 17 real addresses resolved without asking.
- **Multi-tenant from the first table.** Row Level Security on 46 of 46 tables. A new store is configuration, not code.
- **In numbers:** 847 unit tests + 88 against real Postgres, and 13 full conversations stored as specification.

<img src="assets/tomanota-panel.webp" alt="TomaNota store screens: delivery zones, product editor with sizes and extras, and the online menu on a phone" width="100%">

**Full stack:** Node.js 22 · TypeScript · Fastify · Vercel AI SDK over an OpenAI-compatible API · tool calling · Supabase (PostgreSQL, RLS, Realtime) · Redis · WhatsApp Cloud API · React 18 · Vite · Docker · Vitest

</details>

---

<a id="tasador-rag"></a>
## Tasador · property valuations where the AI never sets the price

**Real estate agency in Buenos Aires · Full application verified end to end with real market data** · [Source code](https://github.com/ricardobing/tasador-rag) · [Case study](https://ricardobrossard.com/en/projects/tasador/)

<img src="assets/tasador-case.gif" alt="Tasador in motion: the agent enters the property, the report is built step by step in one or two minutes, and it shows the suggested price, the comparable listings and answers with verified citations" width="100%">

Pricing a property by hand means an hour or more of comparing listings, with no written reasoning. Tasador produces the report in one or two minutes and shows the listings that justify the price. The AI reads and compares; **a written formula calculates the price, never the model**.

> **1 to 2 min per report · 93,544 listings · 2 to 5 US cents per report**

`Python` `FastAPI` `LangGraph` `pgvector` `Next.js 15` `Docker`

<details>
<summary><b>Technical details</b></summary>
<br>

- **A full RAG stack, measured before choosing.** Chunking, local embeddings in pgvector, Spanish full-text search, Reciprocal Rank Fusion and a cross-encoder reranker. They were compared over 113 queries with a paired bootstrap, against acceptance criteria written *before* measuring. Lexical search, the simplest option, won and is the one switched on. Dense retrieval and the reranker are built, measured and switched off.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rag-eval-dark.svg">
  <img src="assets/rag-eval-light.svg" alt="Retriever comparison, nDCG@25 over 113 queries: SQL + recency 0.747, dense truncated 0.805, dense sentence chunks 0.760, lexical 0.821 (switched on), hybrid RRF 0.781, hybrid + reranker 0.790." width="100%">
</picture>

- **An 11-node LangGraph agent** with a Postgres checkpoint: if the process dies at step 6, it resumes at step 6.
- **A two-phase critic.** A deterministic pass traces every number in the generated text back to the data, and one untraceable number rejects the draft. An adversarial model pass follows. Audited with injected fake prices: 50.5% got through at first, and 4.3% after three measured fixes.
- **It knows when to say "I don't know".** With fewer than 5 valid comparables, it returns `INSUFFICIENT_DATA`. A second RAG ("Ask the report") answers with verified citations, or refuses in milliseconds when there's no evidence.
- **In numbers:** 492 backend tests + 55 Playwright E2E tests against the real stack, in CI; a 9-service Docker Compose; cost traced per node.

**Full stack:** Python 3.12 · FastAPI · LangGraph · PostgreSQL 16 + pgvector · Redis · fastembed · LiteLLM · Next.js 15 (React 19, TypeScript) · Docker Compose · GitHub Actions · pytest · Playwright

</details>

---

## More public work

| Project | What it shows |
| --- | --- |
| [**CORIS · Claude tool use agent**](https://github.com/ricardobing/CORIS-claude-tool-use) | Agent built on Anthropic's tool use: agent loop, schemas, parallel tools, prompt-injection defenses, retries with feedback, deterministic fallback, and cost, token and latency metrics |
| [**Doctor de Planillas**](https://github.com/ricardobing/excel-doctor) | Diagnoses and cleans messy Excel files: ~20 detectors, a 0-100 health score, and every fix logged |

## Writing

Technical decisions from these projects, written for business owners and engineers alike:

<!-- BLOG-POST-LIST:START -->
- [What your system needs before an AI agent can answer calls and WhatsApp](https://ricardobrossard.com/en/blog/what-your-system-needs-for-ai-agents/)
- [The top seller isn&#39;t pizza: the first two weeks of a delivery app](https://ricardobrossard.com/en/blog/delivery-app-first-two-weeks/)
- [Six channels, zero manual entry: how a real estate agency&#39;s inquiries come in on their own](https://ricardobrossard.com/en/blog/six-channels-zero-manual-entry/)
- [An AI that chooses instead of writing: from 3 seconds to half a second with Jev](https://ricardobrossard.com/en/blog/an-ai-that-chooses-instead-of-writing/)
- [AI agents that don&#39;t make up numbers: where the model ends and the code begins](https://ricardobrossard.com/en/blog/ai-agents-that-dont-make-up-numbers/)
- [The official WhatsApp API inside your system: a shared inbox and follow-ups that stop on their own](https://ricardobrossard.com/en/blog/official-whatsapp-inside-your-system/)<!-- BLOG-POST-LIST:END -->

[All articles](https://ricardobrossard.com/en/blog/) · [RSS](https://ricardobrossard.com/en/rss.xml)

## How I work

- **I own the problem, not a ticket.** From the first conversation with the owner to the schema, the API, the UI, the deploy and the support after launch.
- **The model never touches the money.** AI reads, talks and judges. Prices, totals and confirmations go through code that tests can pin down.
- **I measure before I decide.** I compare the options with a metric written down beforehand, and I switch on what wins, even when it's the least impressive one.
- **I build with AI agents, and I test like it.** I design the architecture and direct AI coding agents (Claude Code) to build it. Quality comes from automated tests on every push.

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,ts,nodejs,react,nextjs,vite,tailwind&theme=dark" alt="Python, FastAPI, TypeScript, Node.js, React, Next.js, Vite, Tailwind">
  <br>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,redis,docker,githubactions,vercel&theme=dark" alt="PostgreSQL, Supabase, Redis, Docker, GitHub Actions, Vercel">
</p>

**AI:** LangGraph · Vercel AI SDK · Anthropic Claude · OpenAI-compatible APIs · tool calling · RAG (pgvector, full-text, RRF, reranking) · retrieval evaluation (nDCG, MRR, bpref) · eval benches against the real model

**Integrations:** WhatsApp Cloud API · Mercado Pago · Tokko Broker · Gmail API · Google Calendar API · signed, idempotent webhooks · Make

**Quality:** Playwright E2E · Vitest · pytest · CI on every push · RLS and concurrency tests · environments identical to production

<div align="center">

**Systems Engineering, Universidad Tecnológica Nacional (UTN)** · English: professional written communication (docs, email, Slack, PRs)

[Portfolio](https://ricardobrossard.com/en/portfolio/) · [About me](https://ricardobrossard.com/en/about/) · [CV (PDF)](https://ricardobrossard.com/cv/Ricardo-Brossard-CV-EN.pdf) · [LinkedIn](https://linkedin.com/in/ricardo-brossard) · [info@ricardobrossard.com](mailto:info@ricardobrossard.com)

</div>
