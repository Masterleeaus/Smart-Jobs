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

# 2. Smart Tasks

**Smart Tasks** is the user-facing experience for useful actions that help a business prepare, manage, progress and complete jobs. The user should not need to know whether an action is performed by ordinary code or AI.

A task can run in two modes:

### Code-based Smart Tasks

Deterministic plugin or platform operations with no generative AI call and no AI token cost. These should be unlimited as part of the Free product.

Examples:

- Generate job reference numbers.
- Create a job from an accepted quote event.
- Apply a job template.
- Create tasks from a saved checklist.
- Calculate job cost totals from entered values.
- Calculate estimated-versus-actual differences.
- Validate required job fields.
- Detect overdue dates using recorded dates.
- Update status and activity history.
- Schedule configured reminders.
- Dispatch configured notification templates.
- Generate job sheets and completion summaries from recorded information.
- Create an invoicing hand-off when completion requirements are satisfied.
- Maintain audit events and workflow history.

### AI-assisted Smart Tasks

Narrow AI operations for tasks that genuinely benefit from language or image understanding. These may consume a hosted AI allowance.

Examples include summarising job notes, rewriting a customer update, extracting tasks from a supplied description or interpreting job photographs. AI output must be reviewable, and must not silently overwrite authoritative job data or trigger consequential actions.

### Smart Task implementation requirements

- Give every task a stable identifier, clear label, execution mode, inputs, outputs and permission requirements.
- Validate inputs and permissions server-side.
- Use structured outputs for AI-assisted tasks where practical.
- Keep context limited to what the task needs.
- Apply input/output limits, timeouts and safe retry behaviour.
- Use idempotency keys for actions that may be retried.
- Meter hosted AI centrally where available; never trust browser-side counters.
- Record task type, execution mode, outcome and relevant usage metadata.
- Avoid retaining sensitive prompt content unnecessarily.
- Make failures visible and recoverable.
- Keep code-based tasks available when AI allowance is exhausted or hosted AI is unavailable.
- Require review or approval before AI changes consequential job information or communicates commitments to customers.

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
- Implement Smart Tasks registry and unlimited code-based tasks.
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

- Establish agent roles, shared context and orchestration through Supercharged.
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
