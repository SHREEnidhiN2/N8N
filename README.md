# n8n Automation Portfolio: Agency Operations Workflows

Five n8n workflows for a digital-marketing-agency setup (Sales, Ops, Client Success), covering lead routing,
LLM steps with human approval, idempotency, scheduled reporting and error handling.
All data is fake or public demo data. No client or employer data is used.

> 🎥 **Demo videos:** _coming soon (add Loom links in the table below as each is recorded)_

| # | Workflow | Skills shown | Logic tested | Run in n8n + video |
|---|---|---|---|---|
| 0 | `workflows/0-error-alert.n8n.json` Global error alert | Error workflows, actionable alerts | ✅ | ⏳ |
| 1 | `workflows/1-ad-lead-router.n8n.json` Ad Lead Router | Webhooks, JS, dedupe, routing, `gclid`/`fbclid` | ✅ | ⏳ |
| 2 | `workflows/2-call-transcript-to-brief.n8n.json` Call → Fulfillment Brief | LLM structured output, output validation, human gate, ClickUp API | ✅ | ⏳ |
| 3 | `workflows/3-review-reply-drafter.n8n.json` Review Reply Drafter | AI draft + rule checks + Slack approval for client-facing text | ✅ | ⏳ |
| 4 | `workflows/4-duplicate-send-guard.n8n.json` Duplicate-Send Guard | Sub-workflow, idempotency, fail-loudly design | ✅ | ⏳ |
| 5 | `workflows/5-weekly-client-report.n8n.json` Weekly Client Report | Schedule in Eastern time, API pagination, rate limiting, Slack + Gmail | ✅ | ⏳ |

**Status legend:** ✅ the JavaScript in every Code node was syntax-checked and run against test inputs outside n8n. ⏳ = full end-to-end run inside n8n with screenshots and a Loom is still to be added. I update this table as I record each one.

**Import order:** import workflow 4 first, copy its workflow ID, and paste it into the `Duplicate Guard` node in workflows 3 and 5. Set workflow 0 as the Error workflow in the others.

---

|---|
| `1-ad-lead-router.n8n.json` | Ad lead webhook → validate → dedupe → route to rep → Slack |
| `2-call-transcript-to-brief.n8n.json` | Call transcript → LLM brief → verify → human approval → ClickUp task |
| `0-error-alert.n8n.json` | Global error workflow. Set it as the "Error workflow" in both workflows' settings |

---

## 1. Ad Lead Router

**Problem.** Ad leads arrive from Meta, Google and forms in different shapes. Duplicates (people submitting twice, ad platform retries) waste rep time, and leads sit unassigned.

**What it does**
1. Webhook receives the lead and responds immediately, so the ad platform never times out.
2. `Normalize & Validate` (JS) accepts Meta `field_data`, Google `user_column_data` or flat JSON. It lowercases email, normalizes phone to 10 digits, reads `gclid`/`fbclid` to set the source, and stamps the receive time in US Eastern.
3. Invalid leads (no name, no contact info, bad email) go to an alerts channel with the raw payload and are never routed.
4. `Dedupe (24h)` suppresses the same email or phone within 24 hours.
5. `Route to Rep` uses territory first (state → rep), falls back to a default pool, and round-robins within a pool.
6. A Slack message tags the assigned rep with the lead details. The Slack node retries 3 times.

**How I tested**
- Meta-shaped payload, Google-shaped payload, flat JSON: all produce the same normalized object.
- Edge cases: `+1 (555) 123-4567` phone formats, uppercase email, empty name, malformed email, phone-only lead.
- Same lead sent twice: the second is suppressed. A different email with the same phone is also suppressed.
- Unknown state falls back to the default rep. A 3-rep pool rotates in order.
- Tested on a copy of the workflow posting to a private Slack channel before pointing at the live one.

**Pause / rollback.** Toggle the workflow inactive and the webhook stops accepting leads (the ad platform retries). To roll back, re-import the previous JSON export. Export a version before every change.

**Known limits.** Dedupe state uses n8n workflow static data. It resets on manual test runs and isn't shared across queue workers. At higher volume I'd move it to Redis or a database lookup.

---

## 2. Sales Call Transcript → Fulfillment Brief

**Problem.** After a sales call, fulfillment needs a clear brief. Writing it by hand is slow and details get lost between Sales and Ops.

**What it does**
1. Webhook receives `call_id`, `client_name`, `rep`, `call_date` and `transcript`.
2. Input validation rejects missing fields and short transcripts. It dedupes on `call_id` and caps transcript length as a cost guard.
3. The Anthropic API is called with a **forced tool call and JSON schema**, `temperature: 0`, and retries on failure. The prompt says to extract only what was explicitly stated.
4. **Deterministic validation.** Each promised deliverable must include an evidence quote, and code checks that quote appears verbatim in the transcript. Anything the model invented is flagged.
5. **Human gate.** If any issue is found (unverified quote, low confidence, no services, truncation), the brief goes to Slack with Approve / Reject buttons using Slack "Send and Wait". Clean briefs skip the gate.
6. Approved briefs become a ClickUp task through the REST API with the brief as markdown. Rejected ones do nothing except notify.

**How I tested**
- Real-style transcript: structured output arrives, all quotes verified, task created.
- Hallucinated deliverable: flagged `Unverified deliverable`, routed to human review.
- Short transcript, missing `call_id`, repeated `call_id`: rejected with a clear alert.
- Malformed or empty model response: caught by `no structured output`, goes to review.
- API timeout: node retries 3 times, then the error workflow alerts.
- Token usage is captured per run (`tokens`) so cost can be tracked.

**Pause / rollback.** Deactivate the workflow. No data is changed until the ClickUp step, and tasks are tagged `auto-brief` so they can be bulk-found and deleted.

---


---

## 3. Review Reply Drafter (AI draft + human approval)

**Problem.** Replying to Google reviews for local-service clients is slow, and an unreviewed AI reply that promises a refund or mishandles a legal threat can hurt the client.

**What it does**
1. A webhook receives a new review (`review_id`, `client_name`, `rating`, `text`). Bad payloads are rejected with an alert.
2. The **Duplicate Guard** sub-workflow (#4) stops the same review from being drafted twice.
3. **Deterministic triage first.** Code flags escalation keywords (lawyer, fraud, injury...) and sets tone and risk from the rating. Rules live in code, not in a prompt.
4. The LLM (Gemini free tier, so it can be tested at no cost) returns a structured `{reply}` under strict rules: no refunds, no contact info, 40-80 words.
5. **Automated checks on the draft:** valid JSON, length, promise or compensation language, links and phone numbers, escalation flag.
6. **Every draft goes to a human** in Slack with Approve / Reject. Flagged issues are shown to the approver. Approved text is posted to an approved-replies channel. Posting to Google directly needs Business Profile API access, so that step is deliberately left to a human.

**How I tested.** Valid and invalid payloads. A review containing "lawyer" triggers escalation. A draft with "full refund" and a phone number is flagged on both checks. The same `review_id` sent twice drafts once. Malformed LLM output goes to a human with an "invalid JSON" flag.

**Pause / rollback.** Deactivate the workflow. Nothing is posted publicly by the automation, so there is nothing to undo.

---

## 4. Duplicate-Send Guard (reusable sub-workflow)

**Problem.** Retries, webhook re-deliveries and double schedules cause double-sent messages. Writing dedupe logic separately in each workflow means inconsistent fixes.

**What it does.** Any workflow calls it with `guardNamespace`, `guardKey` and `guardTtlHours`. The first caller claims the key and gets `allowed: true`. Repeats inside the TTL get `allowed: false` plus a reason. `guardTtlHours: 0` bypasses it for test runs. Missing inputs **throw**, so the error workflow alerts instead of silently letting duplicates through. Used by workflows 3 and 5. (Workflow 1 has the same idea inline, and moving it here is a planned refactor.)

**How I tested.** First call allowed, second blocked with a timestamp, TTL 0 bypassed, missing key throws.

**Known limits.** Claims are held in n8n static data. This persists only in production runs and is not shared across queue-mode workers. For scale, back it with Redis or a database table.

---

## 5. Weekly Client Report (Mon 9am ET, paginated)

**Problem.** Clients expect a regular performance summary. Building it manually each week is repetitive, and a double send looks unprofessional.

**What it does**
1. A schedule trigger runs Monday 9:00 with the workflow timezone set to `America/New_York`. A manual trigger is included for testing.
2. An ISO-week key goes through the **Duplicate Guard**, so the report sends once per week even if triggered twice. Manual test runs bypass the guard.
3. The HTTP Request node pages through a public API (`skip`/`limit`) until `skip + limit >= total`. It is capped at 20 requests, throttled to 1 request per second, and retries up to 4 times on failure.
4. Code aggregates totals, top sources and top states, then builds a Slack message and an HTML email.
5. It posts to Slack and sends the email through Gmail.

The data source is dummyjson, standing in for a CRM or ads API (GoHighLevel, Google Ads). Only the HTTP node needs swapping.

**How I tested.** Aggregation against multi-page inputs, week-key calculation in Eastern time, guard blocks the second run in the same week, and the pagination stop condition.

**Pause / rollback.** Deactivate the workflow. The email step is the only external side effect, so point it at a test address first.

## Setup checklist
- Free stack: Slack free workspace, Gmail, n8n (Cloud trial or self-hosted), Gemini free API key. Anthropic and ClickUp are only needed for workflow 2.
- Credentials for #3: Header Auth `x-goog-api-key` (Gemini). For #5: Gmail OAuth2.
- Replace `C0REVIEWS`, `C0APPROVED`, `C0REPORTS`, `REPLACE_WITH_GUARD_WORKFLOW_ID`, `REPLACE_WITH_CLIENT_EMAIL`. Check the Gemini model name against the current free models.
- Credentials: Slack API, Header Auth `x-api-key` for Anthropic, Header Auth `Authorization` for ClickUp.
- Replace `C0SALESLEADS`, `C0AUTOALERTS`, `C0FULFILLMENT`, the rep Slack IDs, and `REPLACE_WITH_LIST_ID`.
- Check the model name in `Build LLM Request` against your account.
- Set the Error workflow on both workflows.

## Test requests
```bash
# Lead (use the TEST webhook URL first, then the production URL)
curl -X POST https://YOUR-N8N/webhook-test/ad-lead -H 'Content-Type: application/json' \
  -d '{"full_name":"Jo Smith","email":"Jo@Test.com","phone":"+1 (555) 123-4567","state":"TX","service":"Local SEO","client_id":"acme-hvac","fbclid":"abc123","campaign":"Winter Promo"}'

# Bad lead (should alert, not route)
curl -X POST https://YOUR-N8N/webhook-test/ad-lead -H 'Content-Type: application/json' -d '{"email":"nope"}'

# New review (workflow 3)
curl -X POST https://YOUR-N8N/webhook-test/new-review -H 'Content-Type: application/json' \
  -d '{"review_id":"r-100","client_name":"Acme HVAC","reviewer":"Sam Lee","rating":1,"text":"Technician was late and my lawyer will hear about this."}'

# Weekly report: click "Test workflow" with the Manual Test Run trigger

# Transcript
curl -X POST https://YOUR-N8N/webhook-test/call-transcript -H 'Content-Type: application/json' -d '{
 "call_id":"call-001","client_name":"Acme HVAC","rep":"Dana","call_date":"2026-12-01",
 "transcript":"Dana: Thanks for joining. Tell me about the business. Owner: We are a family HVAC company in Austin, about 12 techs. We get most work from referrals but winter is slow. Dana: What do you want to fix? Owner: More calls from Google, and our Google Business Profile is a mess. Dana: Great. We will set up and optimize your Google Business Profile and run about $2,000 a month in Google Ads targeting Austin. Owner: That works. Can we launch before January 15? Dana: Yes, we will aim for that. I will send the agreement today. Owner: One concern, we tried ads before and got junk leads."
}'
```

## For the application form
Use a short Loom (2-3 min per workflow): show the problem, the canvas, one successful run, one failure case (invalid lead or hallucinated quote), and the pause/rollback steps. Link this README as the doc.
