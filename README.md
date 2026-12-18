# n8n Automation Portfolio: Agency Operations Workflows

Five n8n workflows for a digital marketing agency (Sales, Ops, Client Success). They cover lead routing, LLM steps with human approval, idempotency, scheduled reporting and error handling.

All data is fake or public demo data. No client or employer data is used.

## Overview

| # | Workflow | Skills shown | Logic tested | Run in n8n + video |
|---|---|---|---|---|
| 0 | [Global Error Alert](workflows/0-error-alert.n8n.json) | Error workflows, actionable alerts | ✅ | ⏳ |
| 1 | [Ad Lead Router](workflows/1-ad-lead-router.n8n.json) | Webhooks, JavaScript, dedupe, routing, `gclid`/`fbclid` | ✅ | ⏳ |
| 2 | [Call Transcript → Fulfillment Brief](workflows/2-call-transcript-to-brief.n8n.json) | LLM structured output, output validation, human approval, ClickUp API | ✅ | ⏳ |
| 3 | [Review Reply Drafter](workflows/3-review-reply-drafter.n8n.json) | AI draft, rule checks, Slack approval for client-facing text | ✅ | ⏳ |
| 4 | [Duplicate-Send Guard](workflows/4-duplicate-send-guard.n8n.json) | Sub-workflow, idempotency, fail-loudly design | ✅ | ⏳ |
| 5 | [Weekly Client Report](workflows/5-weekly-client-report.n8n.json) | Eastern-time schedule, API pagination, rate limiting, Slack and Gmail | ✅ | ⏳ |

**Status.** ✅ means the JavaScript in every Code node was syntax-checked and run against test inputs outside n8n. ⏳ means the full end-to-end run in n8n, with screenshots and a Loom walkthrough, is still to come. I'll replace each ⏳ with a video link as I record it.

## Repo layout

```
├── README.md
├── workflows/       n8n workflow JSON files (import these)
└── screenshots/     canvas and execution screenshots
```

## Quick start

1. In n8n, go to **Workflows → Import from file** and import `workflows/4-duplicate-send-guard.n8n.json` first. Copy its workflow ID.
2. Import the other workflows. In workflows 3 and 5, paste the guard's ID into the `Duplicate Guard` node (`REPLACE_WITH_GUARD_WORKFLOW_ID`).
3. Import workflow 0 and set it as the **Error workflow** in the settings of the others.
4. Create credentials and replace the placeholders (see [Setup](#setup)).
5. Send the [test requests](#test-requests) to the **test** webhook URLs first.

---

## 1. Ad Lead Router

**Problem.** Ad leads arrive from Meta, Google and forms in different shapes. Duplicates (double submissions, ad platform retries) waste rep time, and leads can sit unassigned.

**What it does**
1. A webhook receives the lead and responds immediately, so the ad platform never times out.
2. `Normalize & Validate` (JavaScript) accepts Meta `field_data`, Google `user_column_data` or flat JSON. It lowercases the email, normalizes the phone to 10 digits, reads `gclid` / `fbclid` to set the source, and stamps the receive time in US Eastern.
3. Invalid leads (no name, no contact info, bad email) go to an alerts channel with the raw payload and are never routed.
4. `Dedupe (24h)` suppresses the same email or phone within 24 hours.
5. `Route to Rep` assigns by state territory first, falls back to a default pool, and round-robins within a pool.
6. A Slack message tags the assigned rep with the lead details. The Slack node retries 3 times.

**How I tested**
- Meta, Google and flat JSON payloads all produce the same normalized object.
- Edge cases: different phone formats, uppercase email, empty name, malformed email, phone-only lead.
- The same lead sent twice is suppressed, and so is a different email with the same phone.
- An unknown state falls back to the default rep, and a multi-rep pool rotates in order.

**Pause / rollback.** Toggle the workflow inactive and the webhook stops accepting leads (the ad platform retries). To roll back, re-import the previous JSON export. Export a version before every change.

**Known limits.** Dedupe state lives in n8n static data. It persists only in production runs and isn't shared across queue-mode workers. At higher volume I'd move it to Redis or a database.

---

## 2. Sales Call Transcript → Fulfillment Brief

**Problem.** After a sales call, fulfillment needs a clear brief. Writing it by hand is slow, and details get lost between Sales and Ops.

**What it does**
1. A webhook receives `call_id`, `client_name`, `rep`, `call_date` and `transcript`.
2. Input validation rejects missing fields and short transcripts, dedupes on `call_id`, and caps transcript length as a cost guard.
3. The Anthropic API is called with a forced tool call and JSON schema, `temperature: 0`, and retries on failure. The prompt says to extract only what was explicitly stated.
4. **Deterministic validation.** Each promised deliverable needs an evidence quote, and code checks that the quote appears verbatim in the transcript. Anything the model invented is flagged.
5. **Human approval.** If any issue is found (unverified quote, low confidence, no services, truncation), the brief goes to Slack with Approve / Reject buttons. Clean briefs skip the gate.
6. Approved briefs become a ClickUp task through the REST API. Rejected ones only send a notification.

**How I tested**
- A realistic transcript: structured output arrives, all quotes verify, the task is created.
- A hallucinated deliverable is flagged and routed to review.
- A short transcript, a missing `call_id` and a repeated `call_id` are each rejected with an alert.
- A malformed or empty model response goes to review.
- An API timeout retries 3 times, then the error workflow alerts.

**Pause / rollback.** Deactivate the workflow. Nothing external changes until the ClickUp step, and tasks are tagged `auto-brief` so they can be found and deleted in bulk.

---

## 3. Review Reply Drafter (AI draft + human approval)

**Problem.** Replying to Google reviews for local-service clients is slow, and an unreviewed AI reply that promises a refund or mishandles a legal threat can hurt the client.

**What it does**
1. A webhook receives a new review (`review_id`, `client_name`, `rating`, `text`). Bad payloads are rejected with an alert.
2. The Duplicate Guard (workflow 4) stops the same review from being drafted twice.
3. **Deterministic triage first.** Code flags escalation keywords (lawyer, fraud, injury and similar) and sets tone and risk from the rating. The rules live in code, not in a prompt.
4. The LLM (Gemini free tier) returns a structured `{reply}` under strict rules: no refunds, no contact info, 40-80 words.
5. **Automated checks on the draft:** valid JSON, length, promise or compensation language, links and phone numbers, escalation flag.
6. **Every draft goes to a human** in Slack with Approve / Reject, and any flagged issues are shown to the approver. Approved text is posted to an approved-replies channel. Posting to Google directly needs Business Profile API access, so that last step is deliberately left to a human.

**How I tested.** Valid and invalid payloads. A review containing "lawyer" triggers escalation. A draft with "full refund" and a phone number is flagged on both checks. The same `review_id` sent twice drafts only once. Malformed LLM output goes to a human with an "invalid JSON" flag.

**Pause / rollback.** Deactivate the workflow. The automation never posts publicly, so there is nothing to undo.

---

## 4. Duplicate-Send Guard (reusable sub-workflow)

**Problem.** Retries, webhook re-deliveries and double schedules cause double-sent messages. Writing dedupe logic separately in every workflow leads to inconsistent fixes.

**What it does.** Any workflow calls it with `guardNamespace`, `guardKey` and `guardTtlHours`. The first caller claims the key and gets `allowed: true`. Repeats within the TTL get `allowed: false` and a reason. `guardTtlHours: 0` bypasses it for test runs. Missing inputs **throw an error**, so the error workflow alerts instead of silently allowing duplicates. Workflows 3 and 5 use it. Workflow 1 has the same idea inline, and moving it here is a planned refactor.

**How I tested.** The first call is allowed, the second is blocked with a timestamp, TTL 0 bypasses, and a missing key throws.

**Known limits.** Claims are held in n8n static data, which persists only in production runs and isn't shared across queue-mode workers. For scale, back it with Redis or a database table.

---

## 5. Weekly Client Report (Mon 9am ET, paginated)

**Problem.** Clients expect a regular performance summary. Building it by hand each week is repetitive, and a double send looks unprofessional.

**What it does**
1. A schedule trigger runs Monday at 9:00 with the workflow timezone set to `America/New_York`. A manual trigger is included for testing.
2. An ISO-week key goes through the Duplicate Guard, so the report sends once per week even if triggered twice. Manual test runs bypass the guard.
3. The HTTP Request node pages through a public API (`skip` / `limit`) until `skip + limit >= total`. It is capped at 20 requests, throttled to 1 request per second, and retries up to 4 times on failure.
4. Code aggregates totals, top sources and top states, then builds a Slack message and an HTML email.
5. The report goes to Slack and to Gmail.

The data source is dummyjson, standing in for a CRM or ads API (GoHighLevel, Google Ads). Only the HTTP node needs swapping.

**How I tested.** Aggregation across multi-page inputs, the week-key calculation in Eastern time, the guard blocking a second run in the same week, and the pagination stop condition.

**Pause / rollback.** Deactivate the workflow. The email step is the only external side effect, so point it at a test address first.

---

## Setup

**Free stack:** n8n (Cloud trial or self-hosted), a free Slack workspace, Gmail, and a Gemini API key. Anthropic and ClickUp are only needed for workflow 2.

| Workflow | Credentials | Placeholders to replace |
|---|---|---|
| 0, 1 | Slack | `C0AUTOALERTS`, `C0SALESLEADS`, rep Slack IDs in `Route to Rep` |
| 2 | Slack, Anthropic (Header Auth `x-api-key`), ClickUp (Header Auth `Authorization`) | `C0FULFILLMENT`, `REPLACE_WITH_LIST_ID`, model name in `Build LLM Request` |
| 3 | Slack, Gemini (Header Auth `x-goog-api-key`) | `C0REVIEWS`, `C0APPROVED`, guard workflow ID, Gemini model name |
| 4 | none | none |
| 5 | Slack, Gmail OAuth2 | `C0REPORTS`, `REPLACE_WITH_CLIENT_EMAIL`, guard workflow ID |

Slack channel IDs are placeholders. Use your own, and never commit real keys.

## Test requests

Use the **test** webhook URL first (`/webhook-test/...`), then the production URL (`/webhook/...`).

```bash
# Workflow 1: valid lead
curl -X POST https://YOUR-N8N/webhook-test/ad-lead -H 'Content-Type: application/json' \
  -d '{"full_name":"Jo Smith","email":"Jo@Test.com","phone":"+1 (555) 123-4567","state":"TX","service":"Local SEO","client_id":"acme-hvac","fbclid":"abc123","campaign":"Winter Promo"}'

# Workflow 1: invalid lead (should alert, not route)
curl -X POST https://YOUR-N8N/webhook-test/ad-lead -H 'Content-Type: application/json' -d '{"email":"nope"}'

# Workflow 2: call transcript
curl -X POST https://YOUR-N8N/webhook-test/call-transcript -H 'Content-Type: application/json' -d '{
  "call_id":"call-001","client_name":"Acme HVAC","rep":"Dana","call_date":"2026-12-01",
  "transcript":"Dana: Thanks for joining. Tell me about the business. Owner: We are a family HVAC company in Austin, about 12 techs. We get most work from referrals but winter is slow. Dana: What do you want to fix? Owner: More calls from Google, and our Google Business Profile is a mess. Dana: Great. We will set up and optimize your Google Business Profile and run about $2,000 a month in Google Ads targeting Austin. Owner: That works. Can we launch before January 15? Dana: Yes, we will aim for that. I will send the agreement today. Owner: One concern, we tried ads before and got junk leads."
}'

# Workflow 3: review with an escalation keyword
curl -X POST https://YOUR-N8N/webhook-test/new-review -H 'Content-Type: application/json' \
  -d '{"review_id":"r-100","client_name":"Acme HVAC","reviewer":"Sam Lee","rating":1,"text":"Technician was late and my lawyer will hear about this."}'

# Workflow 5: open the workflow and click "Test workflow" (Manual Test Run trigger)
```
