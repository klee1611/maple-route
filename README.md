# Maple Route

A multi-agent AI system that answers questions about a **small set of Canadian immigration topics**, using only official pages stored in a Sanity Knowledge Base:

- Express Entry points (CRS criteria)
- Express Entry job offer points and high-wage occupations after the November 3, 2026 change
- Express Entry categories and programs (category-based selection, Canadian Experience Class, Federal Skilled Worker)
- open work permits for spouses and family members
- post-graduation work permit eligibility
- study permits
- International Experience Canada
- 2026 changes to the Ontario Immigrant Nominee Program
- a few related canada.ca pages, such as the Global Talent Stream

Four AI agents work on each question, and a final code step removes anything the sources don't support. Every claim has a citation, rules the user mentions are flagged if they have changed, and questions outside these pages get a "not covered" answer. Built with tech workers in mind.

**Live:** https://maple-route.vercel.app · **Demo video:** https://youtu.be/zXZ2J_Qg6Qw · **Write-up:** [DEV.to](https://dev.to/kourtneylee1611/maple-route-a-multi-agent-ai-that-checks-whether-canadian-immigration-rules-you-heard-are-still-3jec)

https://github.com/user-attachments/assets/3d31f04e-bea6-4f9e-9b7b-7703c679363d

Maple Route is free to use. If it helped you, you can support it here:

<a href="https://www.buymeacoffee.com/klee1611"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="40"></a>

Information, not legal advice. Not affiliated with the Government of Canada.

## Scope: read this first

Maple Route covers only a **small set of official pages**. Many programs, exceptions and recent updates are not in its sources, so it can't answer every question, and an answer may leave out rules that apply to you.

Use it as a starting point: to learn which options might exist for you, and to notice when a rule you heard about has changed. **Do not use it as legal advice.** Before you make a decision or apply, check the official pages yourself and talk to a licensed immigration consultant (RCIC) or a lawyer.

The Knowledge Base is built from these pages:

| Source | Topic |
|---|---|
| **Express Entry** | |
| [canada.ca: Express Entry CRS criteria](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/check-score/crs-criteria.html) | Express Entry points |
| [canada.ca: 2026 changes to the Express Entry system](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/changes.html) | Overview of 2026 Express Entry changes |
| [canada.ca: High-wage occupations and how we assess them](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/check-score/high-wage.html) | High-wage occupations for job offer points |
| [canada.ca: Express Entry job offer](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/documents/job-offer.html) | Valid job offers for Express Entry |
| [canada.ca: Express Entry category-based selection](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations/category-based-selection.html) | Express Entry categories, such as STEM |
| [canada.ca: Express Entry rounds of invitations](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations.html) | Past Express Entry draws |
| [canada.ca: Canadian Experience Class](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/who-can-apply/canadian-experience-class.html) | Canadian Experience Class eligibility |
| [canada.ca: Federal Skilled Worker Program](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/who-can-apply/federal-skilled-workers.html) | Federal Skilled Worker eligibility |
| [canada.ca: News release, changes to Express Entry for high-wage occupations](https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/10/changes-to-express-entry-for-high-wage-occupations.html) | Announcement of the November 3, 2026 change |
| [canada.ca: Ministerial Instructions 2026-1](https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/ministerial-instructions/express-entry-application-management-system/amendment-2026-1.html) | Legal basis for the 2026 Express Entry changes |
| **Work permits** | |
| [canada.ca: Open work permits for family members, eligibility](https://www.canada.ca/en/immigration-refugees-citizenship/services/work-canada/special-instructions/spouses-dependent-children/eligibility.html) | Spouse and family work permits |
| [canada.ca: Post-graduation work permit, eligibility](https://www.canada.ca/en/immigration-refugees-citizenship/services/study-canada/work/after-graduation/eligibility.html) | Post-graduation work permits |
| [canada.ca: Post-graduation work permit, field of study requirement](https://www.canada.ca/en/immigration-refugees-citizenship/services/study-canada/work/after-graduation/eligibility/field-of-study.html) | Fields of study that qualify for a PGWP |
| [canada.ca: Hire a temporary foreign worker with an LMIA](https://www.canada.ca/en/employment-social-development/services/foreign-workers.html) | Temporary Foreign Worker Program and LMIAs |
| **Study permits** | |
| [canada.ca: Study permit](https://www.canada.ca/en/immigration-refugees-citizenship/services/study-canada/study-permit.html) | Study permit overview |
| [canada.ca: Provincial or territorial attestation letter](https://www.canada.ca/en/immigration-refugees-citizenship/services/study-canada/study-permit/get-documents/provincial-attestation-letter.html) | Attestation letters for study permits |
| **International Experience Canada** | |
| [canada.ca: International Experience Canada, who can apply](https://www.canada.ca/en/immigration-refugees-citizenship/services/work-canada/iec/eligibility.html) | IEC eligibility by country |
| [canada.ca: International Experience Canada, create your profile and get an invitation](https://www.canada.ca/en/immigration-refugees-citizenship/services/work-canada/iec/become-candidate.html) | IEC profiles and invitations |
| **Ontario** | |
| [ontario.ca: 2026 Ontario Immigrant Nominee Program updates](https://www.ontario.ca/page/2026-ontario-immigrant-nominee-program-updates) | OINP changes |
| **General** | |
| [canada.ca: Immigration, Refugees and Citizenship](https://www.canada.ca/en/immigration-refugees-citizenship.html) (3 documents) | IRCC home page and a few related pages, such as the Global Talent Stream |

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>Next.js] -->|POST /api/ask<br/>SSE stream| API[FastAPI<br/>Vercel function]
    API --> L[(Upstash Redis<br/>limits + cache)]
    API --> G

    subgraph G[LangGraph]
        O[orchestrator] --> P[policy_agent]
        P --> S[synthesizer]
        S --> V[verifier]
        V -->|outdated or unsupported,<br/>up to 2 times| P
        V --> F[finalize]
    end

    P <-->|Context MCP| KB[(Sanity<br/>Knowledge Base)]
    V <-->|Context MCP| KB
    G -.-> Groq[Groq LLMs]
    G -.-> LS[LangSmith]
```

Four nodes are LLM agents; `finalize` is plain code.

| Node | Does | Code |
|---|---|---|
| orchestrator | Extracts the user's profile and any rules they state as fact ("premises"). No tools. | `app/graph/nodes.py` |
| policy_agent | Fixed pipeline: pick ≤ 3 Knowledge Base entries (plus the change timeline) → read → extract findings with sources. | `app/graph/nodes.py`, `app/graph/kb.py` |
| synthesizer | Writes the answer as units that reference finding ids. No tools. | `app/graph/nodes.py` |
| verifier | Checks every claim and premise against the cited entry text. Statuses: `supported`, `unsupported`, `outdated`, `conflict`. Loops back to `policy_agent` (max 2) when something is outdated or unsupported. | `app/graph/nodes.py` |
| finalize | Plain code: drops unsupported claims, numbers the sources, builds the "Changed" callouts, adds the disclaimer. | `app/graph/nodes.py` |

System prompts live in `app/prompts/`, one file per step. Each agent uses its own model (one env var per agent), which spreads load across Groq's per-model free-tier limits. Design decisions and measurements are in [docs/design.md](docs/design.md).

### Knowledge Base access

- Endpoint: Sanity Context MCP in Knowledge Base mode, `https://api.sanity.io/v1/context/organizations/<orgId>/mcp/<name>`, with `Authorization: Bearer <SANITY_READ_TOKEN>` (`app/mcp/client.py`). The endpoint has no dataset source attached; a dataset source would override the Knowledge Bases.
- Tools used: `initial_context` (the entry outline, cached for 10 minutes) and `knowledge_base_read` (1–3 entries per call, trimmed to stay inside Groq's per-minute token limit). All calls in a step share one MCP session.
- Provenance: each entry ends with a `## Sources` list. Findings cite a reference number, and `kb.citations()` resolves it to a title, URL and date. A finding whose reference isn't in the entry is dropped.
- Changes: the Knowledge Base generates a policy timeline entry ("What is now outdated" / "What is currently active", with effective dates). The policy agent reads it, and the verifier uses it to mark outdated claims and premises.

### API

`POST /api/ask` with `{ "question": string, "turnstileToken": string }` returns a Server-Sent Events stream:

| Event | Payload |
|---|---|
| `step` | `{ agent, status: "started" \| "finished" \| "waiting", summary }` |
| `claim` | a verified claim |
| `answer` | `{ text, claims, conflicts, sources, disclaimer, revisions }` |
| `quota` | `{ remainingToday }` |
| `error` | `{ code, message }`; codes: `quota_exhausted`, `rate_limited`, `upstream_busy`, `invalid_input`, `internal` |

`GET /api/quota` returns `{ remainingToday, resetsAt }`.

Request handling, in order: input length check → Turnstile → cache lookup (cached answers are free) → per-IP hourly limit → daily answer budget → graph run. A failed run refunds its budget slot. On a Groq 429 the run waits once and retries; it then returns `upstream_busy`, or `quota_exhausted` if the daily Groq limit was hit.

## Running locally

Requirements: Python 3.13 with [uv](https://docs.astral.sh/uv/), Node.js 24.

```bash
cp .env.example .env                       # fill in the values below
uv sync
uv run python scripts/check_mcp.py         # lists the Knowledge Base tools
uv run python -m app.cli "Do I get extra Express Entry points for a job offer?"
uv run python -m app.cli --debug "…"       # also prints premises and verifier verdicts

# API + web app
uv run uvicorn app.main:app --port 8000
cd frontend && npm ci && NEXT_PUBLIC_API_BASE=http://localhost:8000 npm run dev
```

Without Turnstile or Upstash keys, local runs skip the bot check and keep limits in memory.

`scripts/mock_kb_server.py` is a local MCP server with the same tool contract as Context MCP, for working without the real Knowledge Base.

## Tests and evaluation

```bash
uv run pytest -q                           # unit and API tests (no network)
uv run python -m scripts.eval              # test questions vs. a no-tools baseline
uv run python -m scripts.eval --only 7     # one question
```

`scripts/eval.py` runs each test question through the graph and through the same model with no tools, and writes [eval/results.md](eval/results.md). CI (`.github/workflows/ci.yml`) runs the tests, the frontend lint and the frontend build on every push.

## Deployment

The repo is connected to Vercel, and every push to `main` deploys to production. `vercel.json` defines two services in one project: the Next.js app (`frontend/`) and the FastAPI app (`app.main:app`), with `/api/*` routed to FastAPI. Answers stream over SSE from the Python function (Vercel Hobby allows up to 300 s; a typical answer takes 5–20 s).

## Environment variables

| Variable | Secret | Purpose |
|---|---|---|
| `SANITY_POLICY_MCP_URL` | no | Context MCP endpoint for the Policy Knowledge Base |
| `SANITY_READ_TOKEN` | **yes** | Org token with the Context Viewer role |
| `GROQ_API_KEY` | **yes** | Groq API key |
| `MODEL_ORCHESTRATOR`, `MODEL_POLICY_SELECT`, `MODEL_POLICY`, `MODEL_SYNTHESIZER`, `MODEL_VERIFIER` | no | Groq model per step (defaults in `.env.example`) |
| `REASONING_EFFORT` | no | `low` (default), `medium` or `high`, for gpt-oss models |
| `UPSTASH_REDIS_REST_URL` | no | Upstash Redis for limits and cache. Without it, limits are kept in memory per instance |
| `UPSTASH_REDIS_REST_TOKEN` | **yes** | Upstash token |
| `DAILY_ANSWER_LIMIT` | no | Answers per day for the whole app (default 30) |
| `PER_IP_HOURLY_LIMIT` | no | Questions per IP per hour (default 5) |
| `PER_IP_DAILY_LIMIT` | no | Questions per IP per day (default 8). IPv6 addresses are counted per /64 |
| `CACHE_TTL_HOURS` | no | How long a cached answer is kept (default 12) |
| `TURNSTILE_SECRET_KEY` | **yes** | Cloudflare Turnstile server key. Required on Vercel; questions are rejected without it |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | no (public) | Cloudflare Turnstile site key, built into the frontend |
| `TURNSTILE_ALLOWED_HOSTNAMES` | no | Comma-separated hostnames where a Turnstile challenge counts, e.g. `maple-route.vercel.app`. Empty = no check |
| `NEXT_PUBLIC_GA_ID` | no (public) | Optional Google Analytics 4 measurement ID (`G-…`). Loaded only after the visitor clicks “Allow analytics” |
| `LANGSMITH_API_KEY` | **yes** | LangSmith tracing |
| `LANGSMITH_TRACING`, `LANGSMITH_PROJECT` | no | `true`, `maple-route` |
| `LANGSMITH_HIDE_INPUTS`, `LANGSMITH_HIDE_OUTPUTS` | no | `true` in deployed environments: keeps question and answer text out of traces (the privacy page promises this) |

## Limitations

- Only the official pages listed under [Scope](#scope-read-this-first) are in the Knowledge Base. Questions outside them get a "not covered" answer, and answers may miss rules from pages that aren't included.
- The employer lookup (positive LMIA records) is not built. Employer questions get a "not covered" answer.
- Answers are only as current as the Knowledge Base's last refresh of each page.
- Many Knowledge Base citations have a page title but no URL.
- The interface is available in English, Traditional Chinese and Simplified Chinese.

## Privacy

No database of our own and no conversation history. Questions are not stored; cache keys are hashes and cached values hold only the final answer. LangSmith traces (for debugging) record steps, timings, and token counts; question and answer text is hidden (`LANGSMITH_HIDE_INPUTS`/`LANGSMITH_HIDE_OUTPUTS`). Google Analytics runs only if the visitor allows it, and questions are never sent to it. See `/privacy` on the site.

## Disclaimer

Maple Route is a reference to help you see possible options and notice policy changes. It is not legal advice, and it is not complete. For your specific case, talk to a licensed immigration consultant (RCIC) or lawyer.

Built for the [DEV.to Sanity Challenge](https://dev.to/challenges/sanity-2026-09-16) (Path One).
