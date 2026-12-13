# Smart Jobs

**Smart Jobs** is a WordPress job-management plugin for trades and service businesses. It gives business owners and their teams a practical place to organise, schedule, coordinate, document and complete work—from the moment a quote is accepted through to job completion and invoicing.

Smart Jobs is designed as the operational job-management experience within a connected business platform. It should be useful as a standalone plugin while integrating with the wider ecosystem without creating competing sources of truth.

The product follows three levels:

1. **Free** — complete, unlimited manual job management and code-based Smart Tasks.
2. **AI Assistant** — one reactive AI that helps when the user asks.
3. **AI Team** — a proactive, predictive team of specialised AI agents that monitors work, anticipates needs and coordinates appropriate actions.

> **Project status:** This README defines intended product scope and architecture. It does not claim that the described features have already been implemented.

---

## Product purpose

Smart Jobs helps a business reliably deliver the work it has won. It should make it easy to answer:

- What work do we have to do?
- Who is responsible for each job?
- When is the work scheduled?
- What needs to happen before the job can proceed?
- What has been done, and what remains?
- What labour, materials and other costs were used?
- Has the customer approved variations and signed off the completed work?
- Is the job ready to invoice?
- Which jobs need attention before they become problems?

The core product is job execution and operational coordination—not a replacement for quoting, accounting, workforce scheduling or the canonical business-record system.

## Product principles

1. **Unlimited useful Free core:** ordinary job management must not be artificially restricted to force an upgrade.
2. **Manual-first resilience:** users must be able to create, manage and complete jobs without AI.
3. **Reactive Assistant:** AI Assistant is one AI and responds to explicit user requests.
4. **Proactive Team:** AI Team is a coordinated group of specialised agents that monitors, predicts, recommends and performs permitted work.
5. **One source of truth:** job and customer records remain authoritative in Sorted.
6. **Clear ownership:** Smart Jobs owns the job-management user experience; connected platform services retain their defined responsibilities.
7. **Human control:** consequential actions follow business permissions and approval rules.
8. **Reliable operations:** task execution, scheduling, notifications and integrations need retries, idempotency and auditability.
9. **Business-owned data:** labour rates, cost rules, workflows and operational policies belong to the business.
10. **Privacy and security:** tenant isolation, least privilege, secure links and careful handling of customer and job-site information are foundational.
11. **Code before tokens:** deterministic automation should use plugin/platform code, not generative AI.
12. **Graceful degradation:** core job workflows continue when hosted AI or an integration is unavailable.

---

# 1. Free — complete job management

The free WordPress plugin should be a genuinely useful job-management system. Core functionality is unlimited: no artificial job cap, customer cap, staff cap or feature restrictions on ordinary job operations.

### Job creation and records

- Unlimited jobs and job records.
- Create jobs manually.
- Receive or open jobs created from accepted quotes through the platform integration.
- Link jobs to customers, contacts, business locations and job-site addresses.
- Job reference numbers and configurable numbering formats.
- Job title, description, scope, category, priority and status.
- Start date, due date, appointment window and completion date.
- Job duplication and reusable job templates.
- Job-specific instructions, notes and attachments.
- Job history and chronological activity timeline.
- Search, filter, sort and group jobs.
- Archive jobs without losing their history.

### Job lifecycle and status

Provide configurable, understandable job states. A suggested default workflow is:

1. **New** — job created or received.
2. **Ready to schedule** — scope and required information are sufficiently complete.
3. **Scheduled** — appointment, team and resources have been allocated.
4. **In progress** — work has started.
5. **On hold** — work is paused, with a recorded reason.
6. **Awaiting parts or external work** — progress depends on a supply, subcontractor or other prerequisite.
7. **Completed** — work is reported as finished.
8. **Ready for invoicing** — completion information is ready for hand-off to Sorted.
9. **Closed** — the operational workflow is finished.

Businesses should be able to configure status names and permitted transitions without breaking shared lifecycle events or integrations. A status change should record who or what changed it, when, and why where relevant.

### Staff, teams and task management

- Assign jobs to one or more staff members or teams.
- Set a responsible owner and supporting workers.
- Create job tasks, subtasks and checklists.
- Assign task responsibility and due dates.
- Track task completion and blockers.
- Record labour time, notes and work performed.
- Support internal handover notes.
- Record subcontractor responsibilities and progress.
- Show relevant workload and assignment information.

### Job-site documentation

- Upload before, during and after photographs.
- Attach documents, plans, permits and other job files.
- Record site conditions, access information and issues.
- Add timestamped progress notes.
- Record customer instructions and decisions.
- Capture completion evidence and customer sign-off.
- Keep a traceable record of variations and approvals.

### Materials, expenses and actual costs

- Record materials required and quantities.
- Record materials used and quantities consumed.
- Capture supplier and purchase references where available.
- Record labour hours and labour costs.
- Record subcontractor, equipment-hire, travel, disposal and other expenses.
- Track estimated versus actual quantities and costs.
- Record additional costs and explain variances.
- Support job-level cost summaries and profitability reporting.

Smart Jobs records operational job costs and actuals. It must not silently become a second accounting ledger or inventory source of truth where another connected system owns that data.

### Variations and additional work

- Record a requested or discovered variation.
- Describe the additional or changed work.
- Attach photographs and supporting notes.
- Record estimated cost and time impact.
- Track customer approval or rejection.
- Keep the original agreed scope and approved changes distinguishable.
- Send approved commercial changes to the appropriate quote/invoice workflow in Sorted.

Do not treat unapproved additional work as customer-authorised work. Approval records must be auditable.

### Customer communication

- Job confirmation and appointment messages.
- Configurable reminders.
- Progress updates.
- Delay and rescheduling notifications.
- Requests for missing information or access instructions.
- Completion notifications.
- Customer communication history associated with the job.

Use configured WordPress mail or connected communication services. Deterministic templates and event-driven messages should not require generative AI.

### Basic reports and operational views

- Jobs by status, priority, category and date.
- New, active, overdue, paused and completed jobs.
- Jobs awaiting scheduling, parts, approval or invoicing.
- Staff assignments and workload.
- Planned versus actual labour.
- Estimated versus actual materials and other costs.
- Job cost and margin summaries where reliable cost and revenue data are available.
- Job completion and outstanding-work reports.

Reporting must distinguish recorded facts from estimates, predictions and incomplete data.

---

# 2. Smart Tasks — the automation engine

**Smart Tasks** are the reusable actions that make Smart Jobs useful without requiring a conversational AI. A Smart Task has a defined purpose, trigger, inputs, checks, action, outcome and permission policy. It can be run manually, triggered by a job event, or scheduled.

The user should experience one consistent task system. The implementation must distinguish three execution classes:

| Class | Execution | AI usage | Availability |
|---|---|---:|---|
| **Deterministic Smart Task** | Local plugin/platform code and approved APIs | None | Unlimited Free |
| **Bounded AI Smart Task** | One narrow, structured AI operation when language or image understanding is genuinely useful | Small, metered hosted call | Selected opt-in Free tasks, subject to a transparent server-side allowance |
| **Assistant / AI Team task** | User-requested Assistant work or proactive coordinated Team work | According to the relevant hosted service | Paid hosted entitlement |

Free must include unlimited ordinary job management and unlimited deterministic Smart Tasks. A hosted AI allowance may be bounded because it incurs external processing costs; it must never disable local workflows or make the plugin unusable.

## 2.1 Automated Smart Task model

Every automated task should use the same lifecycle:

1. **Trigger:** a specific event, condition or schedule occurs.
2. **Deduplicate:** determine whether this event/task has already been processed.
3. **Gather facts:** retrieve only the relevant job fields and changed records from Sorted and authorised connected services.
4. **Apply rules:** run deterministic checks first.
5. **Decide:** complete the task, create a reminder, prepare a draft, request AI interpretation, or escalate to a person.
6. **Act:** execute only an allowed action through the owning system's API.
7. **Record:** write a compact activity receipt with the trigger, decision, outcome and any approval.
8. **Recover:** retry transient failures safely without duplicating messages, records or assignments.

A task definition should include:

- Stable task ID and version.
- Human-readable name and purpose.
- Trigger event, schedule or manual entry point.
- Required input fields and source-of-truth owner.
- Preconditions and deterministic rules.
- Optional AI operation and its strict input/output schema.
- Permission scope and approval level.
- Idempotency key and retry policy.
- Action handler and owning system.
- Success, skipped, blocked and failed outcomes.
- Audit receipt and notification policy.

Tasks should be composable: one task can emit a typed event that another task consumes. Avoid creating one large opaque automation that performs many unrelated actions.

## 2.2 Free deterministic automated Smart Tasks

These automations run without a generative AI call. They should be unlimited and work when Supercharged, Central or the internet is unavailable, except where a specific connected service is required for its own data.

### Job intake and preparation

| Smart Task | Trigger | Automatic behaviour |
|---|---|---|
| **Accepted Quote → Job** | Sorted reports a quote accepted | Create or link the canonical job, map approved scope/customer/site details, preserve quote references and prevent duplicate jobs. |
| **Job Setup Checklist** | Job created | Apply the relevant business template, required fields, standard tasks and completion checklist. |
| **Readiness Check** | Job created, edited or moved toward scheduling | Check required scope, contact, site address, access details, duration, assigned owner and required approvals. Report missing items; do not invent them. |
| **Pre-start Preparation** | Job becomes scheduled or reaches a configured lead time | Generate a preparation checklist, surface recorded instructions and create reminders for outstanding prerequisites. |
| **Dependency Watch** | A job task, material or approval is marked as a prerequisite | Track whether the dependency is complete and flag the job if it blocks the planned start. |

### Scheduling and daily operations

| Smart Task | Trigger | Automatic behaviour |
|---|---|---|
| **Schedule Handoff** | Job becomes ready to schedule | Send duration, location, skill and resource requirements to Scheduled; display the confirmed allocation returned by Scheduled. |
| **Daily Workboard** | Configured daily time | Compile today's jobs, assigned staff, locations, start windows and known blockers from current records. No AI required. |
| **Overdue and Stalled Check** | Scheduled scan or relevant status/date change | Find jobs past due, inactive beyond a business-defined threshold or stuck in a state. Create one deduplicated alert. |
| **Capacity / Conflict Handoff** | Job assignment or schedule changes | Ask Scheduled to validate availability and surface conflicts; never infer availability from a cached display. |
| **Staff Handover** | Shift end, reassignment or job pause | Generate a factual handover from recorded tasks, notes, time, materials and unresolved blockers. A deterministic template is sufficient. |

### Cost, scope and variation controls

| Smart Task | Trigger | Automatic behaviour |
|---|---|---|
| **Cost Threshold Watch** | Labour, materials or expenses are recorded | Recalculate totals and compare them with approved estimates and configured thresholds. |
| **Scope Change Gate** | A variation or additional work is recorded | Mark it as awaiting approval, preserve original scope and prevent unapproved work from being treated as authorised. |
| **Actuals Capture Reminder** | Job progresses or closes with missing cost/time entries | Prompt the responsible worker to record missing labour, materials or expenses. |
| **Margin Variance Alert** | Actual cost crosses a configured threshold | Notify the authorised owner using the deterministic calculation and recorded inputs. |
| **Repeat Work Recognition** | A completed job is linked to a recurring template or service interval | Create a future reminder or suggested follow-up using owner-configured recurrence rules. |

### Completion and administration

| Smart Task | Trigger | Automatic behaviour |
|---|---|---|
| **Completion Gate** | Worker marks a job complete | Check required tasks, sign-off, photos, documents, variations and actuals. Show what remains; do not falsely mark the job invoice-ready. |
| **Invoice Handoff** | Completion requirements pass and required approvals exist | Send the completion package and approved commercial changes to Sorted for invoicing. Sorted remains authoritative for invoice creation and status. |
| **Customer Notification** | Approved lifecycle event occurs | Send a configured template for confirmation, appointment, delay, progress or completion through the selected communication service. |
| **Record Retention / Archive** | Job is closed and retention conditions are met | Apply the business's configured archive policy without deleting records required by legal, accounting or platform retention rules. |
| **Integration Recovery** | A connected service call fails | Queue a retry with backoff, retain the sync state and alert an administrator after the configured failure threshold. |

The daily workboard, readiness checks, overdue detection, calculations, reminders, completion gates and invoice hand-off should be ordinary code—not AI features disguised as AI.

## 2.3 Bounded AI Smart Tasks — useful intelligence with small calls

Some job tasks benefit from understanding language, voice or photographs. These should be narrow operations with a single defined purpose and compact structured output, not open-ended conversations.

Recommended candidates for a small, opt-in hosted AI allowance:

| AI Smart Task | When it runs | Compact output |
|---|---|---|
| **Scope → Task Extractor** | Once when an accepted quote or new job contains unstructured scope text | Task titles, dependencies, missing details and confidence flags. |
| **Job Note Cleaner** | When a worker asks to tidy dictated or rough notes | A concise factual note, preserving uncertainty and original meaning. |
| **Photo Batch Classifier** | Only when a user selects photos or a configured milestone requests a review | Labels such as progress, damage, installed item or completion evidence; never inferred measurements or compliance. |
| **Missing Information Question Builder** | After deterministic readiness checks identify gaps | The smallest set of useful questions for the customer or job owner. |
| **Customer Update Drafter** | When a meaningful job status change needs a human-readable message | One short draft based only on verified job facts and approved wording. |
| **Variation Scope Classifier** | When a variation is submitted | Whether it appears to add, remove or change scope; the evidence and unresolved questions. Pricing remains deterministic in Sorted/approved quote rules. |
| **Completion Evidence Review** | Once at close-out, on selected evidence | A checklist of visible evidence and possible omissions for human review. |
| **Handover Summary** | At reassignment or shift handover when notes are unstructured | Outstanding work, blockers, decisions and next actions. |
| **Job Knowledge Gap Digest** | In a small scheduled batch, not on every job edit | Repeated missing information or recurring operational gaps for the owner to address. |

These are proposed product capabilities, not a promise that every task will be included in the Free allowance. Prioritise tasks by customer value and measured cost. A task should not call AI simply because it can.

### AI task safety rules

- AI output is a suggestion or structured extraction, not an authoritative job record.
- Never invent measurements, prices, supplier availability, staff availability, legal requirements or site conditions.
- Do not infer hidden defects or certify safety/compliance from photographs.
- Show uncertainty and missing evidence explicitly.
- Keep original notes, source photos and source records available.
- Require review before changing scope, assigning consequential work or communicating commitments.
- Price calculations, totals, thresholds, schedule validation and permissions remain deterministic.
- If output is malformed, low-confidence or contradictory, fail to a human review queue.

## 2.4 Low-token execution architecture

Smart Jobs should adopt the rules-first approach used by Front Desk's Free Smart Tasks architecture: approved/cacheable answers and exact rules first, local deterministic logic next, cached retrieval where useful, and a small hosted model only when the earlier layers cannot resolve the task. Front Desk also treats deterministic local operation and bounded hosted AI as separate capabilities.

Apply that approach to job operations:

1. **Event filtering before inference:** ignore irrelevant changes and process only event types that can affect a task.
2. **Deterministic checks first:** dates, status transitions, required fields, arithmetic, thresholds, dependencies and permissions are code.
3. **Delta-only context:** send only new or changed notes, fields or selected images plus the minimum necessary job context. Do not resend the full job history.
4. **One call, multiple fields:** ask for a compact schema containing all outputs needed for that task rather than multiple sequential prompts.
5. **Batch low-priority analysis:** combine eligible job changes into a single scheduled digest where doing so does not delay urgent work.
6. **Cache by content and version:** reuse a result while its relevant source data, task prompt/schema and policy version are unchanged. Invalidate only when relevant inputs change.
7. **No repeated image analysis:** process a selected image batch once, store the result and re-run only when new evidence or a changed question justifies it.
8. **No default per-job embeddings:** use structured filters, exact matching and keyword search first. Use semantic retrieval only when the business knowledge set and task justify the added cost.
9. **Escalate selectively:** use a more capable model only when a small task is ambiguous, incomplete or high-risk—and only where the user has enabled that processing.
10. **Hard budgets:** enforce per-task input/output limits, timeouts, retry limits, per-site allowances and total service budgets server-side.
11. **No model polling:** scheduled/event-driven code decides when a review is due. An AI agent must not repeatedly wake up just to check whether anything changed.
12. **Reuse shared context:** when multiple specialist roles need the same job facts, retrieve them once and share a scoped structured result rather than repeating the same prompt.

A useful design target is **zero model calls for routine jobs**, one small call for a genuine interpretation task, and a larger or multi-step analysis only when the value and risk justify it. This is an architectural target, not a cost guarantee; measure real token usage, image processing, cache hits, retries and hosting costs before setting public allowances.

### Caching and invalidation

Cache only outputs that are safe to reuse. A cache key should include:
- Tenant/business and job identity.
- Task ID and task version.
- Hash/version of the exact source fields or files used.
- Relevant business policy/configuration version.
- Output schema and model/prompt version where applicable.

Do not share cached customer-specific or job-specific outputs across tenants. Do not reuse a draft after the underlying job facts have changed. Keep a record of when the result was generated and which source version it describes.

### Smart Task usage and cost controls

- Deterministic tasks are unlimited and never consume AI allowance.
- AI Smart Tasks require explicit consent for the relevant data categories and a verified hosted entitlement.
- Publish the allowance and what happens when it is exhausted.
- Enforce budgets on the server, not in browser code.
- Avoid hidden retries, repeated analysis and unbounded image uploads.
- Return a clear allowance-exhausted, consent-required, offline or task-failure result.
- On AI failure, continue the local workflow and offer deterministic or manual alternatives.
- Do not promise a fixed cost per site until production measurements support it.

## 2.5 Smart Task events and action receipts

Use a small, versioned event vocabulary, for example:

- `job.created`
- `job.scope.updated`
- `job.ready_for_scheduling`
- `job.scheduled`
- `job.started`
- `job.blocked`
- `job.cost.recorded`
- `job.variation.submitted`
- `job.variation.approved`
- `job.completion.submitted`
- `job.completed`
- `job.ready_for_invoicing`
- `job.closed`
- `job.assignment.changed`
- `job.note.added`
- `job.evidence.added`

Events should carry identifiers and changed-field references, not copies of entire customer/job records. Consumers fetch the minimum authorised facts they need from the canonical owner.

Every task produces a compact receipt:
- Task and event IDs.
- Tenant and canonical job ID.
- Trigger and source version.
- Execution class (deterministic, bounded AI, Assistant or Team).
- Decision (completed, skipped, draft, approval required, blocked or failed).
- Action performed and owning service.
- Approval identity/time when relevant.
- Retry/idempotency state.
- AI model and token usage metadata when applicable, without unnecessary prompt retention.

This makes automation explainable and prevents silent background changes.

---
# 3. AI Assistant — one reactive AI

AI Assistant is a single on-demand AI assistant. It helps the user when the user explicitly asks for assistance. It does not continuously monitor the business, independently identify work or initiate proactive workflows.

It includes all Free functionality, plus:

### Understand job information

- Analyse job photographs and user-provided descriptions when requested.
- Summarise job scope, notes and history.
- Extract possible tasks, materials and equipment requirements.
- Identify missing information and unclear instructions.
- Explain job records and recorded activity.

### Plan and organise work

- Break a job into tasks and subtasks.
- Suggest an order of work and dependencies.
- Suggest labour requirements and durations, with assumptions.
- Help prepare job checklists and work instructions.
- Identify potential access, logistical or site considerations from supplied information.
- Help prepare a job handover.

### Assist with job execution

- Summarise progress on request.
- Review notes and identify recorded outstanding tasks.
- Draft progress updates, delay notices and completion reports.
- Help interpret job photographs and documentation.
- Suggest how to record a variation or issue.
- Create or update job content when explicitly instructed and authorised.

### Cost and performance assistance

- Compare estimated and actual costs when the user requests it.
- Explain recorded cost variances.
- Identify unusual entries in supplied job data.
- Help analyse labour and materials usage.
- Suggest improvements to future job planning.

### Efficient Assistant behaviour

The Assistant should reuse the same Smart Task registry and deterministic job tools rather than inventing a parallel workflow engine.

- Prefer a tool result or cached structured summary over asking a model to re-read a job.
- For simple commands ("show overdue jobs", "what is missing?"), use deterministic queries and return the result without a model call where practical.
- Use one model turn to understand a multi-part request, then call approved tools; do not ask the model to calculate totals or validate permissions.
- Retrieve only the relevant job, recent changes and linked records.
- Summarise long histories from stored, versioned summaries and fetch original records only when needed.
- Ask one focused clarification when an essential field is missing instead of guessing.
- Keep drafts short by default and let the user request more detail.
- Do not run background monitoring under the Assistant entitlement.

**Interaction model: user initiates → one AI assistant responds → user reviews or approves the result.**

AI Assistant is reactive and request-driven. It should not be marketed as an autonomous monitoring or agent-team product. It may execute a user-requested action within the user's permissions, but it does not independently decide to initiate ongoing operational work.

AI must distinguish observed information from assumptions. It must not invent measurements, material prices, staff availability, compliance requirements or site conditions.

---

# 4. AI Team — proactive, predictive AI workforce

AI Team is fundamentally different from AI Assistant. It is a coordinated team of specialised AI agents that works proactively alongside the business.

It monitors authorised job and workflow information on configured schedules or event triggers, detects patterns and risks, predicts likely needs, coordinates agents and surfaces useful actions before the owner asks.

It includes AI Assistant capabilities, plus:

### Specialised agent roles

**Job Coordinator Agent**
- Monitors job progress and workflow health.
- Detects stalled, overdue or blocked jobs.
- Coordinates specialist agents.
- Prioritises issues and prepares an operational overview.

**Scheduling Agent**
- Detects potential scheduling conflicts.
- Identifies workload pressure and capacity constraints.
- Predicts likely delays using available history.
- Recommends alternative allocations or sequencing.
- Coordinates with Scheduled rather than creating a competing calendar.

**Materials and Resources Agent**
- Identifies jobs with incomplete material requirements.
- Detects potential shortages or missing purchase information from connected data.
- Anticipates resource requirements.
- Flags supply dependencies that may affect delivery.

**Cost and Profitability Agent**
- Monitors estimated versus actual labour and costs.
- Detects unusual cost growth and margin erosion.
- Identifies recurring estimation inaccuracies.
- Predicts potential cost overruns, with confidence and supporting evidence.

**Customer Relations Agent**
- Identifies jobs where a customer update may be due.
- Detects communication gaps.
- Prepares progress, delay and completion messages.
- Coordinates approved customer communication workflows.

**Quality and Completion Agent**
- Checks job records against configured completion requirements.
- Identifies missing checklists, photographs, documents or sign-off.
- Flags unresolved variations and outstanding tasks.
- Prepares completion summaries and invoicing-readiness recommendations.

These are logical agent responsibilities, not a requirement to deploy a separate model or process for every role. Supercharged should orchestrate agents efficiently and share appropriate context.

### Proactive and predictive capabilities

- Monitor authorised job records, status changes, tasks and relevant events.
- Identify jobs likely to miss their due dates.
- Predict potential scheduling and capacity problems.
- Identify jobs at risk of cost overruns.
- Detect recurring delays, rework and operational bottlenecks.
- Identify missing materials, information, approvals or dependencies.
- Predict which jobs may need intervention.
- Surface patterns across completed jobs to improve future planning.
- Recommend workload changes and job sequencing.
- Coordinate customer updates and internal handovers.
- Prepare daily or periodic operational briefings.
- Delegate work between agents and track completion of delegated tasks.

### Efficient AI Team orchestration

AI Team should be proactive without behaving like a collection of agents that continuously call models.

- **Event-driven first:** react to meaningful job events and scheduled business windows, not constant polling.
- **Rules decide when AI is needed:** deterministic monitors identify a real exception, threshold breach or unresolved pattern before an agent is invoked.
- **One coordinator pass:** a coordinator groups related signals and decides which specialist capability is needed. Specialist roles are logical responsibilities; they do not require a separate model call for every role.
- **Shared job context:** fetch a scoped job snapshot once and pass the same structured facts to any required specialist.
- **Batch routine intelligence:** daily briefings, recurring estimation patterns and non-urgent insights should be grouped into scheduled batch jobs.
- **Urgent exceptions stay immediate:** safety-related reports, serious blockers or imminent schedule failures can bypass the batch window, subject to the configured escalation policy.
- **Delta analysis:** compare current facts with the last processed version and analyse only the changes.
- **Agent memory is compact:** retain structured preferences, confirmed business rules and outcome statistics—not repeated full conversation transcripts.
- **No-op is a valid outcome:** if nothing material changed, record a lightweight no-action receipt and do not call a model.
- **Bounded delegation:** agents receive only the data and tools needed for their assigned task. A specialist cannot grant itself another specialist's permissions.

The target is a small number of useful coordinated runs, not a separate LLM call for every agent, job or event. Use stronger models or multi-step reasoning only for genuinely complex, high-value cases.

### Delegation and autonomy

Businesses configure what AI Team may:

- Observe and analyse.
- Recommend.
- Prepare as a draft.
- Assign or update internal tasks.
- Send routine notifications.
- Change job status.
- Contact customers.
- Commit the business to dates, costs or additional work.

The system must respect these permissions. High-impact actions—such as committing to a new appointment, approving additional costs, changing agreed scope, making customer promises or issuing financial documents—must follow configured approval rules.

Every agent action, recommendation, hand-off and material decision should be auditable. Users must be able to understand why an issue was raised and what information supported a prediction.

**Interaction model: ongoing monitoring → agents detect patterns or opportunities → agents coordinate → the user receives proactive insights or permitted actions are performed.**

AI Team is not simply a larger chatbot or a higher usage allowance. Its value is proactive responsibility, predictive insight and coordinated execution.

---

# 5. Scheduling and workforce boundaries

Smart Jobs needs scheduling information, but it should not duplicate Scheduled's calendar and resource-management responsibilities.

Smart Jobs should:
- Store and display job dates and appointment information needed for job operations.
- Request scheduling and allocation through the Scheduled integration.
- Display relevant assignment and availability information returned by Scheduled.
- Publish job requirements, duration estimates and dependencies.
- Receive schedule changes and reflect them in the job workflow.

Scheduled should remain authoritative for the scheduling capabilities it owns, including calendar allocation and availability.

Similarly, Smart Jobs may display staff skills and qualifications relevant to a job, but Skilled remains the source for workforce capability information where integrated.

---

# 6. Ecosystem architecture and data ownership

Smart Jobs is part of a connected suite. Integration contracts must define ownership, authentication, permissions, data mapping, event delivery, retries, idempotency and failure handling.

| Product | Responsibility |
|---|---|
| **Central** | Shared identity, business/site association, subscriptions, billing and entitlements. |
| **Sorted** | Canonical business records, including customers, quotes, jobs and invoices. |
| **Smart Quotes** | WordPress quoting interface and customer-facing quote experience. |
| **Smart Jobs** | WordPress job-management interface and operational job workflows. |
| **Scheduled** | Scheduling, calendar and resource-allocation capabilities. |
| **Skilled** | Workforce skills and capability information. |
| **Supercharged** | Hosted AI runtime, specialised agents, predictions, orchestration, communications and automation. |

### Source-of-truth rules

- Sorted remains the canonical source of truth for job records and their relationships to customers, quotes and invoices.
- Smart Jobs must not create an independent competing job database.
- Smart Jobs may maintain local presentation data, temporary drafts, caches and operational state only where ownership and synchronisation rules are explicit.
- Smart Quotes hands accepted work into the shared job lifecycle through Sorted.
- Smart Jobs sends completion and invoicing-readiness information to Sorted.
- Scheduled owns its scheduling records and allocation rules.
- Skilled owns its workforce capability information.
- Supercharged performs AI processing and orchestration; it does not become the canonical owner of job records.
- Central manages identity and entitlements, not job content.

### Integration requirements

- Authenticate integrations server-side.
- Associate all records with the correct business and site.
- Enforce tenant isolation and role-based permissions.
- Define canonical identifiers and external references.
- Use versioned API/event contracts.
- Handle duplicate and out-of-order events.
- Use retries with backoff and dead-letter or recoverable failure handling.
- Make operations idempotent.
- Record sync status and actionable errors.
- Avoid overwriting newer data with stale updates.
- Support graceful operation during integration outages.

---

# 7. Security, privacy and operational controls

Job records may contain customer contact details, private addresses, site photographs, access instructions and commercially sensitive information. Protect them accordingly.

- Enforce tenant and site isolation server-side.
- Apply role-based permissions to jobs, files, costs and customer data.
- Use secure, expiring links for customer access and uploads.
- Validate and restrict uploaded file types and sizes.
- Protect against unauthorised access to job photographs and attachments.
- Store provider credentials and privileged AI operations server-side.
- Collect only the information needed for each task.
- Keep an audit trail for important changes and approvals.
- Make AI monitoring scope and permissions visible to the business.
- Provide controls to pause or disable proactive agent actions.
- Avoid exposing one customer's job information to another tenant or AI context.

---

# 8. User experience

The interface should work for both business owners in an administration dashboard and workers using a phone on site.

### Main navigation concepts

- **Dashboard:** jobs needing attention, today's work, overdue items and key operational signals.
- **Jobs:** searchable list, filters, statuses and job details.
- **Calendar:** relevant schedule view supplied by Scheduled.
- **My Work:** jobs and tasks assigned to the current user.
- **Tasks:** outstanding and completed job tasks.
- **Customers:** relevant customer and site details linked from Sorted.
- **Materials and Costs:** job requirements, actual usage and cost records.
- **Reports:** operational and cost reporting.
- **Smart Tasks:** available deterministic and AI-assisted actions.
- **AI Assistant / AI Team:** available according to the connected plan.
- **Settings:** job statuses, templates, permissions, notifications and integrations.

### Mobile-first job view

A worker should be able to open a job and quickly:
- See the address, contact and work instructions.
- See assigned tasks and required materials.
- Start, pause and complete work where permitted.
- Record time and materials.
- Add notes and photographs.
- Report an issue or variation.
- Request assistance.
- Capture customer sign-off.

Avoid making field staff navigate complex administration screens to record routine job progress.

---

# 9. Delivery roadmap

## Phase 1 — Free job-management foundation

- Define plugin structure, onboarding, permissions and business/site association.
- Establish the Sorted integration contract and canonical job identity.
- Build job list, search, filters and job detail views.
- Implement job creation, editing, status transitions and activity history.
- Implement customers and site references through Sorted.
- Build staff assignment and job task/checklist workflows.
- Add notes, attachments and job photographs.
- Implement labour, materials and expense recording.
- Add variations and approval records.
- Build basic customer communication templates and notifications.
- Add job sheets, completion records and sign-off.
- Implement the versioned Smart Tasks registry, event vocabulary, automated task catalogue and unlimited code-based execution.\n- Add bounded, consent-gated AI Smart Tasks with delta-only context, cache/version invalidation, batch processing, strict schemas and server-side budgets.\n- Add task receipts, idempotency, retry/recovery and an AI no-op path for unchanged jobs.
- Add operational reports and invoicing-readiness hand-off.
- Test tenant isolation, permissions, file security, lifecycle transitions, event idempotency and integration failure recovery.

## Phase 2 — AI Assistant (reactive, single-agent)

- Connect securely to Central entitlements and Supercharged.
- Add request-driven job analysis using text and photographs.
- Implement job summarisation and task extraction.
- Add requested planning and checklist generation.
- Add requested progress, cost and completion analysis.
- Support drafting and refining customer communications.
- Ensure AI suggestions are reviewable and actions are permission-checked.
- Meter hosted AI usage centrally where applicable.

## Phase 3 — AI Team (proactive, multi-agent)

- Establish agent roles, shared context and event-driven orchestration through Supercharged.\n- Implement rules-first monitoring, delta analysis, shared context and batched non-urgent intelligence to minimise model calls.\n- Add cost/usage observability for model calls, image inputs, cache hits, retries and no-op decisions.
- Implement authorised event-driven and scheduled monitoring.
- Add proactive job-risk and delay detection.
- Add scheduling and capacity predictions using Scheduled data.
- Add material and resource dependency monitoring.
- Add estimated-versus-actual cost analysis.
- Add customer communication and completion-readiness agents.
- Implement agent delegation, hand-offs and action tracking.
- Add configurable autonomy and approval policies.
- Add daily briefings, alerts and predictive operational insights.
- Test agent permissions, isolation, auditability, duplicate events and safe recovery.

## Phase 4 — Ecosystem integration and optimisation

- Complete the Smart Quotes → Sorted → Smart Jobs lifecycle.
- Improve Scheduled and Skilled integration.
- Complete job completion → Sorted invoicing hand-off.
- Add relevant accounting, inventory, supplier and field-service integrations where justified.
- Improve prediction quality using approved historical outcomes.
- Measure reliability, job completion time, cost variance, user adoption and operational value.

---

# 10. Success measures

Evaluate the product by whether it helps businesses deliver work more reliably and profitably.

Potential measures:
- Time from quote acceptance to job readiness.
- Percentage of jobs with complete scope and required information.
- On-time job completion rate.
- Frequency and causes of scheduling conflicts.
- Estimated versus actual labour and material variance.
- Job margin variance.
- Rework and incomplete-job rates.
- Time from completion to invoice readiness.
- Customer communication timeliness.
- AI prediction usefulness and accuracy.
- Proactive issues detected early enough to prevent disruption.
- Agent action success, approval and correction rates.

AI predictions should be evaluated against actual outcomes, not merely the number of alerts generated.

---

## Out of scope and boundaries

Smart Jobs should not:
- Become a second source of truth for quotes, customers, jobs or invoices.
- Replace Sorted's canonical business records.
- Replace Scheduled's calendar and allocation engine.
- Replace Skilled's workforce capability records.
- Become an accounting ledger.
- Treat AI estimates or predictions as verified facts.
- Allow unapproved variations to become authorised work.
- Make consequential customer or financial commitments outside configured permissions.
- Disable core job-management features when AI is unavailable.
- Artificially restrict ordinary Free job management to force upgrades.

---

## Working definition

**Smart Jobs helps trades and service businesses organise and deliver their work—from accepted quote to completed job and invoicing hand-off—with unlimited practical job management for everyone, one reactive AI assistant for on-demand help, and a proactive, predictive team of specialised agents for businesses ready to delegate and anticipate more of their operations.**

The central product distinction is:

- **Free:** manage the jobs.
- **AI Assistant:** ask one AI to help manage the jobs.
- **AI Team:** a proactive team of AI agents helps manage the work before problems and opportunities need to be raised by the owner.
