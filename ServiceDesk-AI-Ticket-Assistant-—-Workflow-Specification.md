# ServiceDesk AI Ticket Assistant — Workflow Specification

**Course:** Week 1, Day 1 — Lab 1  
**Status:** Proposed design; not implemented  
**Scope:** Ticket summarization, category suggestion, and troubleshooting recommendations  
**Production code changes:** None

## 1. Problem and objective

Employees spend time reading ticket descriptions, determining what type of issue is reported, and identifying sensible next troubleshooting steps. Add an optional AI assistant to reduce initial triage effort while preserving the employee's authority over decisions and the existing ServiceDesk business rules.

### In scope
- Summarize a ticket's title and description accurately and concisely.
- Suggest one category **from the categories actually supported by ServiceDesk** (to be verified in Lab 2).
- Suggest up to three safe, relevant investigation or troubleshooting steps.
- Present suggestions for employee review and allow acceptance, editing, or rejection.
- Continue normal ticket handling when AI analysis is unavailable.

### Out of scope
- Automatic ticket status changes, priority changes, assignment, or closure.
- Execution of commands, system administration, or other remediation actions.
- Modifying production code or database schema in this lab.
- Claiming a confirmed diagnosis from a short ticket description.
- Searching historical tickets or internal documentation (possible later enhancement).

## 2. Actors and ownership

| Actor/component | Responsibility |
|---|---|
| Customer | Submit a support request through the normal UI. |
| ServiceDesk backend | Authenticate/authorize, validate and persist ticket using existing domain rules. |
| AI analysis coordinator (proposed) | Prepare minimal input, invoke provider, manage timeouts/errors. |
| AI model | Produce recommendations, not binding decisions. |
| Output validator (proposed) | Enforce expected JSON structure, allowed categories, size and safety constraints. |
| Authorized employee | Review, edit, accept, or reject AI recommendations. |
| Audit/history mechanism (proposed integration) | Record employee decisions and relevant metadata according to the existing audit model. |

## 3. Proposed end-to-end workflow

1. A customer creates a ticket through the existing ServiceDesk workflow.
2. ServiceDesk validates and saves the ticket **independently of AI**.
3. An AI analysis request is initiated after successful persistence (automatic vs. employee-triggered and synchronous vs. queued remain open decisions).
4. The integration layer sends the ticket title, description, and valid categories after minimizing/redacting sensitive data as required.
5. The model returns a structured summary, category suggestion, and troubleshooting steps.
6. The application checks completion/refusal status, parses and validates output, and rejects unusable recommendations.
7. The UI presents recommendations as **AI suggestions**, not facts or automatic changes.
8. An authorized employee accepts, edits, or rejects each applicable recommendation.
9. Any resulting ticket update uses existing authorization, concurrency, business rules, and history mechanisms.
10. On failure, the ticket remains available for ordinary human handling; optional analysis may be retried.

## 4. Proposed input contract (conceptual)

| Field | Required | Guidance |
|---|---|---|
| TicketId | Yes (internal correlation) | Keep internal unless provider requires correlation. |
| Title | Yes | Use existing validated ticket title. |
| Description | Yes | Use existing description; cap size where appropriate. |
| AllowedCategories | Yes | Retrieve from actual application configuration/domain; verify in Lab 2. |
| KnowledgeSources | No | Future approved troubleshooting guides or retrieved resolutions. |
| TicketVersion | Recommended | Helps detect stale analysis before applying recommendations. |

**Data protection:** Never include API credentials, authentication tokens, passwords, or unrelated customer information. Evaluate whether personal identifiers in ticket text must be redacted prior to external transmission. API keys stay server-side.

## 5. Proposed output contract (illustrative)

```json
{
  "summary": "Outlook freezes when opening large attachments.",
  "suggestedCategory": "Software",
  "suggestedSolutions": [
    "Inspect Outlook application errors.",
    "Check memory and CPU usage while reproducing the problem."
  ],
  "requiresHumanReview": true
}
```

**Important:** `Software` is only an example. Verify actual category values during Lab 2. `requiresHumanReview` can be an application-set invariant instead of model-generated output.

### Validation rules
- Required fields must be present and have the correct types.
- Summary must be nonblank, concise, and consistent with the ticket text.
- Suggested category must belong to the **verified** allowed set; otherwise do not apply it.
- Suggestions must be nonblank, limited in number, actionable and safe to review.
- No recommendation is automatically applied or executed.
- Treat AI text as untrusted content. A ticket description must not be able to override system instructions or authorize actions.
- Model confidence numbers, if added later, must not be treated as calibrated probabilities without evaluation.

## 6. Exceptions and fallback behavior

| Situation | Required response |
|---|---|
| Provider unavailable / 5xx | Keep ticket; show assistance unavailable; optional controlled retry. |
| Rate limited / quota exhausted | Keep ticket; defer analysis or allow manual work; avoid aggressive retries. |
| Timeout / cancellation | Keep ticket; report analysis incomplete; allow safe retry. |
| Provider refusal / incomplete response | Do not display a fabricated analysis. |
| Invalid JSON/schema | Discard AI recommendation; log a safe diagnostic; do not reject ticket. |
| Unknown category | Do not update ticket category; show unclassified or request employee choice. |
| Unsupported or risky solution | Flag or suppress for employee review; never execute automatically. |
| Ticket changed since analysis began | Mark suggestions stale and require fresh review/reanalysis before use. |

## 7. Non-functional requirements (initial)

- **Reliability:** Core ticket creation and management must work with AI turned off.
- **Security:** Keep secrets server-side; protect provider calls, logs, and access to analyses.
- **Privacy:** Minimize ticket data sent to external providers and agree on retention requirements.
- **Observability:** Track request correlation, success/failure, duration, token usage, and cost without logging sensitive prompt content by default.
- **Cost control:** Use output limits, reasonable input sizes, and an approved model; record usage per analysis.
- **Testability:** Provider integration must be mockable; evaluate against repeatable ticket cases.
- **Maintainability:** Preserve current ServiceDesk architectural boundaries; placement to be verified in Lab 2.

## 8. Acceptance criteria for the *future* implementation

1. Given a valid saved ticket, the system can request AI assistance without altering the ticket's normal creation behavior.
2. A valid analysis contains a readable summary, a permitted category suggestion, and safe troubleshooting recommendations.
3. Invalid, incomplete, or refused provider output is not treated as a successful analysis.
4. AI recommendations are visibly identified as suggestions requiring employee review.
5. Only authorized users can accept or apply recommendations through existing business workflows.
6. Provider failures never prevent employees from accessing or processing tickets.
7. Stale analyses cannot silently overwrite newer ticket data.
8. A documented sample-ticket test set allows comparison of correctness, usefulness, and failure behavior.

## 9. Open architecture questions for Day 1 — Lab 2

1. Are categories modeled today? Where are their allowed values defined?
2. Which existing ticket read/use-case API supplies the necessary title and description?
3. Should analysis be triggered by ticket creation, an employee button, or both?
4. Do existing outbox/RabbitMQ/worker facilities fit a queued analysis workflow, or is an on-demand call enough for V1?
5. Which Shell, Core, Repository, and WebApi boundaries should hold interfaces, orchestration, and HTTP provider code?
6. How should an analysis be stored or cached (or should it remain transient initially)?
7. How will ticket versions/concurrency tokens prevent applying stale suggestions?
8. Which existing permissions and append-only ticket history operations cover employee acceptance/rejection?
9. Are there approved category definitions, historical resolutions, or knowledge-base articles that can ground recommendations?
10. Which existing tests cover ticket creation under integration failure and authorization rules?

## 10. Worked sample and evaluation

**Input title:** Outlook freezes  
**Input description:** "My laptop is very slow. Outlook freezes several times a day. Restarting did not help."

**Acceptable summary:** Customer reports degraded laptop performance and repeated Outlook freezes despite restarting.  
**Category:** A verified Software-type category, if supported; otherwise no automatic category assignment.  
**Suggestions:** Inspect resource use and Outlook errors; ask for error details.  
**Human decision:** Employee can accept/edit/reject suggestions and investigate before any technical action.

Evaluate future runs on factual faithfulness, category validity, safe recommendations, useful brevity, response latency, and approximate cost.

## 11. Lab completion and next activity

**Lab 1 output:** This workflow design; no production changes.  
**Next:** Day 1, Lab 2 — audit the current ServiceDesk repository against Section 9 and issue an evidence-based readiness assessment.  
**Do not claim architecture readiness before inspecting the current source.**
