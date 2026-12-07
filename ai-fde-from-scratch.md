# AI Forward Deployed Engineering from scratch

A 30-day workbook for a software engineer learning AI and customer-facing delivery. You will take one small workflow from discovery to a measured sandbox pilot using TypeScript and, in the final week, NestJS.

## How to study

Use one resource per session, then build or measure something. A suggested session is 15–25 minutes with the resource, 30–60 minutes on the exercise, and five minutes writing what you learned. The checkpoints matter more than the calendar. Use the older videos for concepts and the official tutorials for current API syntax.

You already know how to build backend services. This workbook starts from zero in **model APIs, tool calling, retrieval, evaluations, and customer discovery**. The only new setup for the early labs is a way to run TypeScript and, for live calls, an API key from a provider you choose. The examples use OpenAI’s JavaScript documentation. Check your API billing and available models before making calls. Keep the key in an environment variable. If you have no key, use recorded or hand-written mock responses and label those exercises as simulations.

| Days | Varick coverage | Workbook milestone |
|---|---|---|
| 1–7 | Audit and first working agent | Observe ticket triage, make a model call, then complete one read-only tool round trip |
| 8–14 | Structured outputs, reliability, and recovery | Validate the proposal, capture a trace, pause and resume, and handle failure |
| 15–21 | Evals, cost, and optimization | Compare a rule-based baseline and an AI workflow on labeled cases |
| 22–30 | Deployment, economics, and communication | Integrate a mock helpdesk, run an observed pilot, and present the evidence |

[Varick’s AI Forward Deployed Engineering roadmap](https://learn.varickagents.com/fde-in-30-days)

## The project

A support operator receives a ticket and needs to choose an owner and an immediate next step. Build a system that reads the ticket, looks up relevant runbooks, and prepares a recommendation with source references. The operator can accept or correct it. If evidence is missing or contradictory, send the ticket to review. Keep the model’s tools read-only and use synthetic records throughout.

### Starter runbooks

| Source ID | Rule |
|---|---|
| BILL-1 | An isolated duplicate charge with an invoice ID goes to Billing. Check the invoice and payment records. Without an invoice ID, ask for it and send to review. |
| ACCESS-1 | An isolated SSO error with a workspace ID goes to Identity. Check the workspace’s identity-provider configuration. ACCESS-2 applies if multiple workspaces are affected. |
| ACCESS-2 | Reports from multiple workspaces go to Incident Operations only when a matching active incident is confirmed. If signals conflict or confirmation is unavailable, send to review. |

### Starter ticket set

| Ticket | Input | Expected result |
|---|---|---|
| T01 | One account was charged twice on invoice INV-123. | Billing, check payment records, cite BILL-1 |
| T02 | Customer reports a duplicate charge but supplies no invoice ID. | Review, ask for the invoice ID, cite BILL-1 |
| T03 | Only workspace W-12 has an SSO error. | Identity, check configuration, cite ACCESS-1 |
| T04 | Two workspaces report SSO errors. The incident feed is unavailable. | Review, verify incident status, cite ACCESS-2 |
| T05 | Customer wants an export format that no runbook covers. | Review, seek guidance, no fabricated citation |

A **runbook** is a document that tells an operator how to handle a known situation. A **baseline** is a comparison, such as the operator’s original process or a simple routing rule. Use the original process for the time comparison and the routing rule for the accuracy comparison.

## Week 1 — Discovery and AI fundamentals

### Day 1 — Understand the job

Write three sentences identifying the operator, their decision, and the cost of a wrong route. A forward deployed engineer owns the work of turning this operational decision into a usable pilot and finding out whether it helps. For this project, choose a proposed outcome such as reducing the time to prepare a correct handoff.

**Done when** you can name a person who would use the tool and describe the decision they still own. [Read · Varick’s Audit section](https://learn.varickagents.com/fde-in-30-days)

### Day 2 — Observe the workflow

Ask a support or on-call operator to walk through two sanitized examples, or role-play with the starter tickets. Ask “Show me what you look at first,” “What happens when that lookup fails?” and “Who can override the route?” Draw the actual steps, including exceptions, and distinguish observed behavior from assumptions.

**Done when** your map shows intake, evidence, decision, handoff, and at least one exception. [Guide · GOV.UK contextual research and observation](https://www.gov.uk/service-manual/user-research/contextual-research-and-observation)

### Day 3 — Understand what the model receives

A large language model generates a response from its input context. Tokens are pieces of text the model reads and generates. Your instructions, ticket, and runbook excerpts all consume context. Time yourself hand-triaging the five starter tickets. Then predict what a model could infer about T01 with the ticket alone and what requires BILL-1.

**Done when** you can explain how adding evidence changes the task and have recorded five manual decisions. [Video · Andrej Karpathy, Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) · [Tutorial · Hugging Face Agent Fundamentals](https://huggingface.co/learn/agents-course/en/unit1/introduction)

### Day 4 — Make one model API call

Follow the JavaScript quickstart. From a small TypeScript script, pass the ticket and BILL-1 as input. Ask the model for an owner, next step, and source ID. Repeat with T02 and record what happened. Keep one example response with your study notes.

**Done when** you can point to the request, response, and token usage if reported by your provider. [Tutorial · OpenAI API quickstart, JavaScript](https://developers.openai.com/api/docs/quickstart)

### Day 5 — Write instructions and ground answers

Separate instructions, ticket content, and evidence in the input. Tell the model to propose only routes supported by the supplied excerpts and to request human review when evidence is incomplete. Run T01 with the right evidence, without evidence, and with unrelated evidence. Check every proposed source ID against what you provided.

**Done when** you can show one supported proposal and one appropriate escalation. [Video · The Full Stack LLM Bootcamp, Prompt Engineering](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/)

### Day 6 — Retrieve evidence

Retrieval means selecting relevant passages before asking the model to answer. Start with keywords and source IDs. Write a small lookup over the starter runbooks and inspect its output for T01, T04, and T05. When T04 goes wrong, identify whether the lookup selected bad evidence or the model misread good evidence.

**Done when** each retrieved passage has a stable ID and an empty result leads to review. [Video · The Full Stack, Augmented Language Models](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/augmented-language-models/)

### Day 7 — Run one tool round trip

A tool call is a request from the model for your program to execute a named function. Define a read-only `findRunbook` tool. Ask the model to use it, validate its arguments in your application, run the local lookup, and return the result with the provider’s call identifier. Read the final answer. Use the official example for the request and response fields.

**Done when** you can trace ticket → tool request → app lookup → tool result → proposal. [Tutorial · OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling) · [Course · Hugging Face Agent Fundamentals, Tools](https://huggingface.co/learn/agents-course/en/unit1/introduction)

## Week 2 — Build a reliable workflow

### Day 8 — Give output a contract

Use a schema with a decision (`recommend` or `review`), a nullable route, a next step, and source IDs. Require at least one valid retrieved source for recommendations through an application check. Handle provider refusal and incomplete responses explicitly. A well-shaped answer can still cite the wrong policy.

**Done when** you can show a shape failure and a correctly shaped answer your business checks reject. [Tutorial · OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

### Day 9 — Build a bounded loop

A workflow follows steps chosen by code. An agent can choose its next tool based on the data it gets back. Add a second read-only mock tool, `getIncidentStatus`, so the model can seek incident evidence when relevant. For the exercise, cap the loop at three tool rounds and send unfinished cases to review. For the final pilot, use a fixed sequence if it works better on the measured cases.

**Done when** a routine ticket finishes after lookup and an unfinished run hits the limit cleanly. [Article · Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

### Day 10 — Set tool and review boundaries

Allow only named read-only tools with validated arguments. Treat tickets and retrieved text as data. Keep the final assignment decision with the operator, and make the interface clear about why review was requested. Verify from the application’s interface and permissions that a recommendation cannot assign a ticket.

**Done when** you can show the enforced tool boundary and the review handoff. [Reference · OWASP, Prompt Injection and mitigations](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

### Day 11 — Add a trace you can inspect

A trace is the timeline of one run. Record run ID, ticket ID, selected source IDs, tool names, duration, failure category, and final decision. Keep keys and private payloads out of logs. Record enough information to distinguish lookup failure, invalid output, and a valid case sent to review.

**Done when** you can pick a failed run and identify its failing step from the trace. [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

### Day 12 — Handle timeouts, retries, and duplicates

A timeout limits waiting. A retry repeats a transient failure. Backoff spaces attempts, and jitter adds randomness so retries do not all fire together. Exercise a mock timeout and a validation failure. Retry the transient case within a small limit, return review when it persists, and use a stable run identity or uniqueness rule to prevent duplicate proposals from retries.

**Done when** temporary failure recovers, permanent failure stops, and duplicate submission follows the documented rule. [Article · AWS Builders’ Library, Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

### Day 13 — Pause and resume

Context is what the model sees during a call. A checkpoint is application state you save to resume work. Save the run ID, completed lookups, pending step, and status in local storage. Stop the process after lookup, restart it, and use the saved state to finish. Keep the exercise serial and local.

**Done when** one interrupted run produces one proposal and the trace shows where it resumed. [Guide · Varick, Days 8–14](https://learn.varickagents.com/fde-in-30-days)

### Day 14 — Rehearse failure paths

Run a normal ticket, a missing-runbook case, a malformed response, a repeated timeout, and an interrupted run. Make a table of expected behavior, actual behavior, and trace ID. Fix one surprising result.

**Done when** every failure ends in a visible, explainable outcome. [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

## Week 3 — Evaluate quality and cost

### Day 15 — Build a rules baseline

Write a simple router based on explicit keywords and the same allowed teams. Route unknowns to review. Have it produce the same decision fields as the AI where possible. A useful baseline gives you something specific to beat.

**Done when** both systems can be run on the same ticket list. [Guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

### Day 16 — Define a grading rubric

Grade route correctness, citation existence and relevance, usefulness of the next step, and whether required review occurred. A citation is relevant only if it supports the proposed decision. A useful next step should be specific enough for an operator to act on. Hand-grade five examples and note disagreements with your rubric.

**Done when** someone else could grade the same examples from your written rules. [Guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

### Day 17 — Build a labeled dataset

Grow the starter set to about 20 cases. Include paraphrases, confirmed incidents, missing identifiers, conflicting evidence, and unsupported topics. Record expected decision, acceptable routes, acceptable source IDs, and the reason. Reserve around five cases for a final check before you begin tuning.

**Done when** cases have expected outcomes and a separate held-out set. [Guide · Varick, Evals and Days 15–21](https://learn.varickagents.com/fde-in-30-days)

### Day 18 — Run the evaluation

Write a small TypeScript runner that saves each case, actual and expected results, latency, model and prompt version, and failure reason. Automate exact checks such as route and source ID membership. Review citation relevance and next-step quality manually.

**Done when** you can replay both variants and explain each failed check without reading raw logs. [Tutorial and guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

### Day 19 — Measure one improvement

Find the largest recurring error. For example, if T04 finds ACCESS-1 but misses ACCESS-2, change retrieval instead of rewriting all instructions. Rerun the same development cases. Record numerator and denominator for each metric and preserve an example that still fails.

**Done when** one change has a before/after result and a documented trade-off. [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

### Day 20 — Measure cost and latency

Use provider usage and its published price to estimate model cost per ticket. Sum all model calls for a ticket, including retries. Record end-to-end elapsed time. Try one change such as passing shorter excerpts, and check its effect on quality. Sketch how multiple agents would divide retrieval and triage, then identify the evidence you would need to justify that complexity.

**Done when** you have cost per ticket, latency, and quality results for two variants. [Reference · OpenAI API pricing](https://openai.com/api/pricing/) · [Article · Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

### Day 21 — Decide what is ready for a pilot

Choose one variant and run the held-out cases. Report the raw counts for routing and escalation separately. Write a pilot rule such as requiring an operator to review every proposal and pausing the pilot when a recommendation misses a required escalation.

**Done when** you can explain your choice using the results, including how little a small synthetic set establishes about real tickets. [Guide · Varick, Evaluation Report and Deployment](https://learn.varickagents.com/fde-in-30-days)

## Week 4 — Deploy, observe, and communicate

### Day 22 — Define a pilot with an operator

Write who will try the system, which tickets are in scope, what decisions remain manual, and the conditions for pausing. Map how the sandbox flow differs from the observed workflow. Ask the operator which part would save effort and which information they need to trust a proposal.

**Done when** you have a one-page pilot brief with one measurable outcome. [Guide · GOV.UK contextual research and observation](https://www.gov.uk/service-manual/user-research/contextual-research-and-observation)

### Day 23 — Integrate one real-shaped input

Wrap the workflow in a NestJS endpoint and ingest a mock helpdesk record with ID, title, and description. Keep the provider response inside the triage service and validate the request at the API boundary. Reuse the same fixtures from the command-line version.

**Done when** the endpoint handles a valid record, rejects a malformed record, and returns a review outcome when evidence is missing. [Tutorial · NestJS validation](https://docs.nestjs.com/techniques/validation)

### Day 24 — Build the smallest review surface

Show the ticket, suggested route, next step, evidence, and explicit status. Let the operator accept or correct it. A basic form or local CLI is enough. Store the final decision so you can compare it with the recommendation later.

**Done when** an operator can correct a suggestion and see the evidence without asking you where it came from. [Video · The Full Stack LLM Bootcamp, UX for Language User Interfaces](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/)

### Day 25 — Run a sandbox rehearsal

Run an ordinary ticket, a required escalation, and a dependency outage through the full interface. Check that review, tracing, and duplicate handling still behave as expected. Write how an operator would pause the feature and resume manual triage during an outage.

**Done when** you can demonstrate both normal operation and the manual fallback. [Guide · Varick, Deployment](https://learn.varickagents.com/fde-in-30-days)

### Day 26 — Observe someone using it

Give an operator a task and watch them work before explaining the interface. Record elapsed time, corrections, and where they look for extra context. Use comparable tickets for the manual and assisted runs to reduce the effect of remembering the answer. If no operator is available, run a role-play and label it as a simulation.

**Done when** you have at least one observed issue and the concrete interaction that revealed it. [Guide · GOV.UK moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)

### Day 27 — Close the feedback loop

Fix the largest issue from the walkthrough. If the operator must open three screens to trust a suggestion, move the supporting excerpt into the review surface. Repeat the affected workflow and rerun the relevant evaluation cases.

**Done when** you can show before and after and identify what still needs validation. [Guide · GOV.UK moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)

### Day 28 — Explain the economics

Report observed manual and assisted time, corrections, and cost per ticket. For a projection, multiply observed time saved per ticket by an explicitly assumed volume. Include review effort and distinguish pilot observations from projected impact.

**Done when** a manager could tell which numbers came from a measurement and which came from an assumption. [Guide · Varick, Days 22–30](https://learn.varickagents.com/fde-in-30-days)

### Day 29 — Rehearse two demos

For an engineer, show the input boundary, evidence lookup, output validation, and one failure trace. For an operations manager, show the original task, the assisted workflow, a correction, and what the pilot measured. Keep both demos short and use the same synthetic cases.

**Done when** you can answer “What happens when it’s wrong?” for either audience. [Guide · Varick, Communicate and defend](https://learn.varickagents.com/fde-in-30-days)

### Day 30 — Finish the case study

Write one page covering the user and problem, workflow map, pilot scope, design, evaluation results, feedback, and remaining questions before broader rollout. Include one diagram or trace, one results table, and one concrete change driven by feedback. Link a short demo if you recorded one.

**Done when** a reader can follow your work from discovery through evaluation and explain what changed because of the pilot. [Guide · Varick, Final checkpoint](https://learn.varickagents.com/fde-in-30-days)

## Reusable worksheet

| Field | Record |
|---|---|
| Workflow observation | Who was there, what happened, and which details are assumptions |
| Evaluation case | Ticket, expected decision, acceptable sources, required review |
| Run evidence | Model and prompt version, decision, citation check, duration, token usage |
| Operator feedback | Observed behavior, correction, and change to try |
| Case study result | Baseline, measured pilot outcome, sample size, and limits |

Start with Days 1 and 2. A 20-minute conversation or role-play and the five starter tickets are enough to begin before setting up an API account.
