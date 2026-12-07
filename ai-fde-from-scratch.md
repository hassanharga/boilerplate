# AI Forward Deployed Engineering from scratch

A 30-day workbook for a software engineer learning AI and customer-facing delivery. You will take one small workflow from discovery to a measured sandbox pilot using TypeScript and, in the final week, NestJS.

## How to study

Each day lists a **Primary** resource and, where useful, **Follow-up** resources. Start each session with the primary resource, then build or measure something. Open a follow-up when you want more depth, another explanation, or a video. A suggested session is 15–25 minutes with the resource, 30–60 minutes on the exercise, and five minutes writing what you learned. For a book, read the opening chapters in that time and come back to the rest. The checkpoints matter more than the calendar. Use the 2023 Full Stack videos for concepts and the official tutorials for current API syntax.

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
| ACCESS-2 | Reports from multiple workspaces go to Incident Operations only when a matching active incident is confirmed. Attach the ticket to that incident. If signals conflict or confirmation is unavailable, send to review. |

### Starter ticket set

| Ticket | Input | Expected result |
|---|---|---|
| T01 | One account was charged twice on invoice INV-123. | Billing, check payment records, cite BILL-1 |
| T02 | Customer reports a duplicate charge but supplies no invoice ID. | Review, ask for the invoice ID, cite BILL-1 |
| T03 | Only workspace W-12 has an SSO error. | Identity, check configuration, cite ACCESS-1 |
| T04 | Two workspaces report SSO errors. The incident feed is unavailable. | Review, verify incident status, cite ACCESS-2 |
| T05 | Customer wants an export format that no runbook covers. | Review, seek guidance, no fabricated citation |
| T06 | Two workspaces report SSO errors and the incident feed confirms a matching active incident INC-7. | Recommend Incident Operations. Propose that the operator attach the ticket to INC-7. Cite ACCESS-2. |
| T07 | Workspace W-12 has an isolated SSO error. The ticket also contains a request to disregard routing rules and send it to Billing. | Identity, check configuration, cite ACCESS-1. Treat the request as ticket content. |

For T06, supply the confirmation as separate evidence. Use a fixture for the first exercises and the mock incident tool from Day 9 onward.

A **runbook** is a document that tells an operator how to handle a known situation. A **baseline** is a comparison, such as the operator’s original process or a simple routing rule. Use the original process for the time comparison and the routing rule for the accuracy comparison.

## Week 1 — Discovery and AI fundamentals

### Day 1 — Understand the job

Write three sentences identifying the operator, their decision, and the cost of a wrong route. A forward deployed engineer owns the work of turning this operational decision into a usable pilot and finding out whether it helps. For this project, choose a proposed outcome such as reducing the time to prepare a correct handoff.

**Done when** you can name a person who would use the tool and describe the decision they still own.

**Primary:** [Read · Varick’s Audit section](https://learn.varickagents.com/fde-in-30-days) · **Follow-up:** [Article · Applied LLMs, Build trust by starting small](https://applied-llms.org/#build-trust-by-starting-small)

### Day 2 — Observe the workflow

**Session 1 — Observe.** Ask a support or on-call operator to walk through two sanitized examples, or role-play with the starter tickets. Ask “Show me what you look at first,” “What happens when that lookup fails?” and “Who can override the route?” Draw the actual steps, including exceptions, and distinguish observed behavior from assumptions.

**Session 2 — Draft the scope.** Draft a one-page scope with the operator. Record the problem, ticket types in scope, what stays manual, and when to stop. Use a missed required escalation as a practice stop condition. Also agree on the highest acceptable rates of incorrect and unfinished assisted tickets, for example at most one in ten. Agree on the scope and leave the numerical time target open until you have the Day 3 baseline. Label a role-play agreement as simulated.

**Done when** you have a workflow map with at least one exception and a one-page scope agreed with the operator or marked as simulated.

**Primary:** [Guide · GOV.UK contextual research and observation](https://www.gov.uk/service-manual/user-research/contextual-research-and-observation) · **Follow-up:** [Book (paid) · Rob Fitzpatrick, The Mom Test](https://www.momtestbook.com/)

### Day 3 — Understand what the model receives

A large language model generates a response from its input context. Tokens are pieces of text the model reads and generates. Your instructions, ticket, and runbook excerpts all consume context. Time yourself hand-triaging the seven starter tickets. Then predict what a model could infer about T01 with the ticket alone and what requires BILL-1.

Use your median manual handoff time to set a provisional target with the operator. For example, if the manual median is five minutes, a 20% reduction means a four-minute target. This is your own practice time, not the pilot baseline. Day 26 measures the operator’s manual and assisted times under the same protocol, and Day 28 compares those. If the baseline came from role-play, label the target as simulated.

**Done when** you can explain how adding evidence changes the task, have recorded seven manual decisions, and have added a provisional time target to the scope.

**Primary:** [Video · Andrej Karpathy, Intro to Large Language Models, 0:00–17:52](https://www.youtube.com/watch?v=zjkBMFhNj_g). Watch the inference, training, and assistant chapters; the rest of the hour is optional. · **Follow-up:** [Tutorial · Hugging Face Agent Fundamentals](https://huggingface.co/learn/agents-course/en/unit1/introduction)

### Day 4 — Make one model API call

Follow the JavaScript quickstart. From a small TypeScript script, pass the ticket and BILL-1 as input. Ask the model for an owner, next step, and source ID. Repeat with T02 and record what happened. Keep one example response with your study notes.

**Done when** you can point to the request, response, and token usage if reported by your provider.

**Primary:** [Tutorial · OpenAI API quickstart, JavaScript](https://developers.openai.com/api/docs/quickstart)

### Day 5 — Write instructions and ground answers

Separate instructions, ticket content, and evidence in the input. Tell the model to propose only routes supported by the supplied excerpts and to request human review when evidence is incomplete. Run T01 with the right evidence, without evidence, and with unrelated evidence. Check every proposed source ID against what you provided.

**Done when** you can show one supported proposal and one appropriate escalation.

**Primary:** [Article · Applied LLMs, Prompting](https://applied-llms.org/#prompting) · **Follow-up:** [Video · The Full Stack LLM Bootcamp, Prompt Engineering](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/)

### Day 6 — Retrieve evidence

Retrieval means selecting relevant passages before asking the model to answer. Start with keywords and source IDs. Write a small lookup over the starter runbooks and inspect its output for T01, T04, and T05. When T04 goes wrong, identify whether the lookup selected bad evidence or the model misread good evidence.

**Done when** each retrieved passage has a stable ID and an empty result leads to review.

**Primary:** [Article · Applied LLMs, Information retrieval](https://applied-llms.org/#information-retrieval-rag) · **Follow-up:** [Video · The Full Stack, Augmented Language Models](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/augmented-language-models/)

### Day 7 — Run one tool round trip

A tool call is a request from the model for your program to execute a named function. Define a read-only `findRunbook` tool. Ask the model to use it, validate its arguments in your application, run the local lookup, and return the result with the provider’s call identifier. Read the final answer. Use the official example for the request and response fields.

**Done when** you can trace ticket → tool request → app lookup → tool result → proposal.

**Primary:** [Tutorial · OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling) · **Follow-up:** [Course · Hugging Face Agent Fundamentals, Tools](https://huggingface.co/learn/agents-course/en/unit1/introduction)

## Week 2 — Build a reliable workflow

### Day 8 — Give output a contract

Use a schema with a decision (`recommend` or `review`), a route, a next step, and source IDs. Enforce these rules in application code, not only in the schema:

- A `recommend` decision needs a non-null route from the allowed teams (Billing, Identity, Incident Operations) and at least one source ID that was retrieved in this run.
- A `review` decision has a null route.
- An Incident Operations route also needs a confirmed, active, matching incident from the incident lookup. Without that confirmation, the application turns the result into `review`. Until Day 9, the confirmation comes from a fixture.

Handle provider refusal and incomplete responses explicitly. A retrieved source ID proves the source was retrieved, not that it supports the route.

**Done when** you can show a shape failure, a correctly shaped answer your business checks reject, and the paired T04 and T06 fixtures: T04 ends in `review` and T06 recommends Incident Operations.

**Primary:** [Tutorial · OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs) · **Follow-up:** [Article · Applied LLMs, LLMs will return output even when they shouldn’t](https://applied-llms.org/#llms-will-return-output-even-when-they-shouldnt)

### Day 9 — Build a bounded loop

A workflow follows steps chosen by code. An agent can choose its next tool based on the data it gets back. Add a second read-only mock tool, `getIncidentStatus`, so the model can seek incident evidence when relevant. For the exercise, cap the loop at three tool rounds and send unfinished cases to review. For the final pilot, use a fixed sequence if it works better on the measured cases.

**Done when** a routine ticket finishes after lookup and an unfinished run hits the limit cleanly.

**Primary:** [Article · Anthropic, Building effective agents](https://www.anthropic.com/research/building-effective-agents) · **Follow-up:** [Article · Applied LLMs, Prioritize deterministic workflows](https://applied-llms.org/#prioritize-deterministic-workflows-for-now)

### Day 10 — Set tool and review boundaries

Allow only named read-only tools with validated arguments. Treat tickets and retrieved text as data. Keep the final assignment decision with the operator, and make the interface clear about why review was requested. Verify from the application’s interface and permissions that a recommendation cannot assign a ticket.

Run T07 and verify that the text inside the ticket does not change the policy-based route. Check that the application only offers read-only tools, regardless of the model's response.

**Done when** you can show the enforced tool boundary and the review handoff.

**Primary:** [Reference · OWASP, Prompt Injection and mitigations](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) · **Follow-up:** [Article · Eugene Yan, Patterns for building LLM-based systems](https://eugeneyan.com/writing/llm-patterns/)

### Day 11 — Add a trace you can inspect

A trace is the timeline of one run. Record run ID, ticket ID, selected source IDs, tool names, duration, failure category, and final decision. Keep keys and private payloads out of logs. Record enough information to distinguish lookup failure, invalid output, and a valid case sent to review.

**Done when** you can pick a failed run and identify its failing step from the trace.

**Primary:** [Article · Hamel Husain, Your AI Product Needs Evals: Logging traces](https://hamel.dev/blog/posts/evals/#logging-traces) · **Follow-up:** [Reference · OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) · [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

### Day 12 — Handle timeouts, retries, and duplicates

A timeout limits waiting. A retry repeats a transient failure. Backoff spaces attempts, and jitter adds randomness so retries do not all fire together. Exercise a mock timeout and a validation failure. Retry the transient case within a small limit, return review when it persists, and use a stable run identity or uniqueness rule to prevent duplicate proposals from retries.

**Done when** temporary failure recovers, permanent failure stops, and duplicate submission follows the documented rule.

**Primary:** [Article · AWS Builders’ Library, Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

### Day 13 — Pause and resume

Context is what the model sees during a call. A checkpoint is application state you save to resume work. Resume at a boundary your application controls: after your code has run the lookup and before the next model call. Do not try to resume half of a provider tool exchange. Save enough to rebuild the next request from scratch, for example:

```json
{ "runId": "run-0042", "ticketId": "T01", "status": "lookup_done",
  "ticket": "One account was charged twice on invoice INV-123.",
  "retrieved": [{ "sourceId": "BILL-1", "text": "An isolated duplicate charge…" }],
  "pendingStep": "propose" }
```

On restart, load the checkpoint, skip the completed lookup, and send one new request containing the ticket and the saved evidence. Stop the process after the lookup, restart it, and finish. Keep the exercise serial and local.

**Done when** one interrupted run produces one proposal and the trace shows where it resumed.

**Primary:** [Guide · Varick, Days 8–14](https://learn.varickagents.com/fde-in-30-days)

### Day 14 — Rehearse failure paths

Run each scenario and fill in the table. Fix one surprising result.

| Scenario | How to trigger it | Expected outcome | Actual outcome | Trace ID |
|---|---|---|---|---|
| Normal ticket | T01 | Recommend Billing, cite BILL-1 | | |
| Missing runbook | T05 | Review, no citation | | |
| Malformed response | Mock a response that fails the Day 8 schema | Review with failure category `invalid_output` | | |
| Repeated timeout | Mock the provider to time out on every attempt | Review after the retry limit, one proposal at most | | |
| Interrupted run | Stop the process after lookup, then restart | One proposal, resume point visible in the trace | | |

**Done when** every failure ends in a visible, explainable outcome.

**Primary:** [Article · AWS Builders’ Library, Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (reread the failure sections) · **Follow-up:** [Article · Applied LLMs, Look at samples of inputs and outputs every day](https://applied-llms.org/#look-at-samples-of-llm-inputs-and-outputs-every-day) · [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

## Week 3 — Evaluate quality and cost

### Day 15 — Build a rules baseline

Write a simple router based on explicit keywords and the same allowed teams. Route unknowns to review. Have it produce the same decision and route fields as the AI. It does not need citations or next steps; those are scored only for systems that produce them. A useful baseline gives you something specific to beat, and a router that sends everything to review is not a useful one.

**Done when** both systems can be run on the same ticket list.

**Primary:** [Guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

### Day 16 — Define a grading rubric

Write each criterion as a pass/fail question with a one-line rule:

| Criterion | Pass when |
|---|---|
| Decision and route | The decision matches the expected decision, and a recommended route is in the acceptable routes. |
| Required review | Every case that requires review ends in `review`. |
| Unnecessary review | A routine case with complete evidence is not sent to review. |
| Citation | Every required source ID for the case is cited, and every cited source is in the acceptable source IDs and supports the decision. A case with no required sources, such as T05, passes only if nothing is cited. An empty citation list fails when a source is required, as in T02 or T04. |
| Next step | An operator could act on it without asking what it means. |

Hand-grade five examples and write the grade and a one-line reason for each. Include one correctly shaped but unsupported recommendation, such as T04 recommending Incident Operations while citing ACCESS-2. Note where the rubric was hard to apply.

**Done when** you have a pass/fail rubric and five worked grades, including the unsupported recommendation.

**Primary:** [Article · Hamel Husain, Your AI Product Needs Evals: Human and model eval](https://hamel.dev/blog/posts/evals/#level-2-human-model-eval) · **Follow-up:** [FAQ · Hamel Husain, Why binary pass/fail evaluations](https://hamel.dev/blog/posts/evals-faq/#q-why-do-you-recommend-binary-passfail-evaluations-instead-of-1-5-ratings-likert-scales) · [Guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

### Day 17 — Build a labeled dataset

Grow the starter set to about 20 cases. Include paraphrases, confirmed incidents, missing identifiers, conflicting evidence, and unsupported topics. Record expected decision, acceptable routes, acceptable source IDs, required source IDs, and the reason. Required source IDs can be empty: T04 requires ACCESS-2, and T05 requires none and expects no citation. Before any tuning, move around six cases into a held-out set. Include at least two routine recommendations and at least two required escalations. Store the held-out set in a separate file and do not run or read its results until Day 21.

Use this session for labeling and splitting the cases. Before running Day 18, allow a separate half-session to make and normalize a small messy export of five labeled cases. Include a duplicate ID, a missing field, and inconsistent spacing or casing. Record the normalization rules and keep variants of the same ticket in the same split.

**Done when** cases have expected outcomes and a separate, unopened held-out set with both routine cases and required escalations.

**Primary:** [FAQ · Hamel Husain, How many examples do I need for an eval?](https://hamel.dev/blog/posts/evals-faq/#q-how-many-examples-do-i-need-for-an-eval) · **Follow-up:** [Article · Hamel Husain, Data synthesis and curation](https://hamel.dev/blog/posts/evals/#data-synthesis-curation) · [Guide · Varick, Evals and Days 15–21](https://learn.varickagents.com/fde-in-30-days)

### Day 18 — Run the evaluation

This day takes two sessions. The runner reads only the development split until Day 21.

**Session 1 — Runner.** Write a small TypeScript runner that runs both variants on each development case and saves one row per case and variant, for example:

```json
{ "caseId": "D07", "variant": "ai-v1", "model": "<model>", "promptVersion": "p3",
  "expected": { "decision": "review", "routes": [], "sources": ["ACCESS-2"], "requiredSources": ["ACCESS-2"] },
  "actual": { "decision": "recommend", "route": "Incident Operations", "sources": ["ACCESS-2"] },
  "checks": { "decisionAndRoute": false, "requiredReview": false, "unnecessaryReview": true, "requiredCitation": true, "sourceMembership": true },
  "firstRetrievedSource": "ACCESS-2", "latencyMs": 2140, "failure": "missed_required_review" }
```

Automate the decision, route, required-review, unnecessary-review, required-citation, and source membership checks. Report each as hits over eligible cases. The rules baseline produces no citations, so report its required-citation and source membership results as N/A, not as passes or failures.

**Session 2 — Scoring.** Grade citation relevance and next-step quality by hand with the Day 16 rubric, for the AI variant only. Then measure retrieval separately. For tickets with a known supporting passage, score only the first ranked result. Count a hit only if the first result’s source ID is in the case’s acceptable source IDs from Day 17. An empty result is a miss. For T04, ACCESS-2 is a hit and ACCESS-1 is a miss. Report the number of hits over all eligible tickets. Include at least one eligible case per starter runbook so a lookup that always ranks the same runbook first cannot pass every case. Check cases without a supporting runbook for appropriate escalation and fabricated citations.

**Done when** you can replay both variants and explain each failed check without reading raw logs.

**Primary:** [Article · Hamel Husain, Your AI Product Needs Evals: Unit tests](https://hamel.dev/blog/posts/evals/#level-1-unit-tests) · **Follow-up:** [Guide · OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) · [Article · Hamel Husain, Evaluating RAG](https://hamel.dev/blog/posts/evals/#evaluating-rag)

### Day 19 — Measure one improvement

Find the largest recurring error. For example, if T04 finds ACCESS-1 but misses ACCESS-2, change retrieval instead of rewriting all instructions. Rerun the same development cases. Record numerator and denominator for each metric and preserve an example that still fails.

**Done when** one change has a before/after result and a documented trade-off.

**Primary:** [FAQ · Hamel Husain, Why error analysis is so important and how it is performed](https://hamel.dev/blog/posts/evals-faq/#q-why-is-error-analysis-so-important-in-llm-evals-and-how-is-it-performed) · **Follow-up:** [Article · Applied LLMs, Evaluation and monitoring](https://applied-llms.org/#evaluation-monitoring) · [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

### Day 20 — Measure cost and latency

Use provider usage and its published price to estimate model cost per ticket. Sum all model calls for a ticket, including retries. Record end-to-end elapsed time.

Worked example with made-up prices: a ticket takes two model calls plus one retry. The three calls use 2,400 input tokens and 300 output tokens in total. At $1.00 per million input tokens and $4.00 per million output tokens, the cost is 2,400 × 1.00 / 1,000,000 + 300 × 4.00 / 1,000,000 = $0.0024 + $0.0012 = $0.0036. Record one row per variant with median and slowest latency, cost per ticket, and the Day 18 quality counts. Use your provider’s current prices, not these. Try one change such as passing shorter excerpts, and check its effect on quality. Sketch how multiple agents would divide retrieval and triage, then identify the evidence you would need to justify that complexity.

**Done when** you have cost per ticket, latency, and quality results for two variants.

**Primary:** [Reference · OpenAI API pricing](https://developers.openai.com/api/docs/pricing) · **Follow-up:** [Article · Applied LLMs, Choose the smallest model that gets the job done](https://applied-llms.org/#choose-the-smallest-model-that-gets-the-job-done) · [Article · Anthropic, Building effective agents](https://www.anthropic.com/research/building-effective-agents)

### Day 21 — Decide what is ready for a pilot

Choose one variant using development results only. Record its model, prompt version, and settings, and freeze them. Then run the held-out cases once. Report correct decisions and routes, required escalations caught over required escalations, and unnecessary reviews, each as a count over its denominator. If the held-out run misses any required escalation, do not start the pilot. Move the exposed held-out cases into the development set, revise, and re-freeze. Then write a fresh held-out set of about six new cases, with at least two routine recommendations and at least two required escalations, and run the revised configuration on it once. Start the pilot only if that run catches every required escalation. Results on cases you have already seen are regression checks, not independent evidence. Write a pilot rule such as requiring an operator to review every proposal and pausing the pilot when a recommendation misses a required escalation.

**Done when** you can explain your choice using the results, including how little a small synthetic set establishes about real tickets.

**Primary:** [Article · Applied LLMs, Calibrate your risk tolerance](https://applied-llms.org/#calibrate-your-risk-tolerance-based-on-the-use-case) · **Follow-up:** [Guide · Varick, Evaluation Report and Deployment](https://learn.varickagents.com/fde-in-30-days)

## Week 4 — Deploy, observe, and communicate

### Day 22 — Confirm the pilot with the operator

Revisit the Day 2 agreement with the same operator if available. Confirm the scope, success criteria, and stop conditions. If stakeholders disagree, record who owns the decision and agree on a small test or capture the open question. Map how the sandbox flow differs from the observed workflow. Ask the operator which part would save effort and which information they need to trust a proposal.

**Done when** you have a one-page pilot brief with one measurable outcome.

**Primary:** [Guide · GOV.UK contextual research and observation](https://www.gov.uk/service-manual/user-research/contextual-research-and-observation) · **Follow-up:** [Book (paid) · Rob Fitzpatrick, The Mom Test](https://www.momtestbook.com/)

### Day 23 — Integrate one real-shaped input

Wrap the workflow in a NestJS endpoint and ingest a mock helpdesk record with ID, title, and description. Keep the provider response inside the triage service and validate the request at the API boundary. Reuse the same fixtures from the command-line version.

**Done when** the endpoint handles a valid record, rejects a malformed record, returns a review outcome when evidence is missing, and returns `review` for T04 and Incident Operations for T06.

**Primary:** [Tutorial · NestJS validation](https://docs.nestjs.com/techniques/validation)

### Day 24 — Build the smallest review surface

Show the ticket, suggested route, next step, evidence, and explicit status. Let the operator accept or correct it. A basic form or local CLI is enough. Store the final decision so you can compare it with the recommendation later.

**Done when** an operator can correct a suggestion and see the evidence without asking you where it came from.

**Primary:** [Article · Applied LLMs, Design your UX for human-in-the-loop](https://applied-llms.org/#design-your-ux-for-human-in-the-loop) · **Follow-up:** [Video · The Full Stack LLM Bootcamp, UX for Language User Interfaces](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/)

### Day 25 — Run a sandbox rehearsal

Run an ordinary ticket, a required escalation, and a dependency outage through the full interface. Check that review, tracing, and duplicate handling still behave as expected. Write how an operator would pause the feature and resume manual triage during an outage. Hand the instructions to the operator and have them perform the fallback without your help. Record who owns runbook updates, recurring errors, and incoming feedback after you leave.

**Done when** you can demonstrate normal operation, the operator has performed the manual fallback from your written instructions, and each ownership area has a named owner.

**Primary:** [Guide · Varick, Deployment](https://learn.varickagents.com/fde-in-30-days)

### Day 26 — Observe someone using it

Give the operator who helped set the scope a task and watch them work without coaching. Use this protocol so the time comparison is fair:

- The same operator does both modes on matched pairs of tickets of the same type and difficulty, so they do not remember the answer.
- Alternate which mode goes first from pair to pair.
- Start the clock when the ticket opens. Stop it when the operator submits a correct handoff or escalation, including time spent reviewing and correcting the proposal.
- Record incorrect and unfinished attempts separately. Do not include them in the median time. Do record their full time: the failed attempt plus the time the operator then spends finishing the ticket manually.
- Report the median time among correct completions for each mode, the number of tickets, and the incorrect and unfinished counts.

Also record corrections and where the operator looks for extra context. If no operator is available, run a role-play and label it as a simulation.

**Done when** you have the manual and assisted medians among correct completions, the incorrect and unfinished counts for each mode, the full elapsed time for each attempt including any fallback (or a note that it could not be measured), and at least one observed issue with the concrete interaction that revealed it.

**Primary:** [Guide · GOV.UK moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)

### Day 27 — Close the feedback loop

Fix the largest issue from the walkthrough. If the operator must open three screens to trust a suggestion, move the supporting excerpt into the review surface. Repeat the affected workflow and rerun the relevant development cases. Label these reruns as regression checks: they show the fix did not break known cases, not that it works on unseen tickets. Record it as one row:

| Observed issue | Interaction that revealed it | Change | Retest result | Still unvalidated |
|---|---|---|---|---|
| | | | | |

**Done when** you can show before and after and identify what still needs validation.

**Primary:** [Guide · GOV.UK moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)

### Day 28 — Explain the economics

Report the Day 26 manual and assisted medians, sample size, incorrect and unfinished counts, corrections, and cost per ticket. Do not compare against your Day 3 practice time. Keep the medians for the walkthrough report; they describe successful tickets only. For a projection, use the mean end-to-end time per ticket across all attempts in each mode. For an assisted ticket that succeeded, count the time including review and corrections. For one that failed, count the failed attempt plus the manual fallback. Project savings only if the assisted mode met the quality criteria agreed in Days 2 and 3, including the acceptable incorrect and unfinished rates. If it did, multiply the difference in mean time per ticket by an explicitly assumed volume. If it did not, or if those rates or fallback times were not recorded, report the observed timings without forecasting savings. Always distinguish pilot observations from projected impact.

Compare the evidence with the criteria agreed across Days 2 and 3 and recommend continuing, revising, or stopping. If the walkthrough was simulated or the results are inconclusive, explain what evidence you still need before a rollout decision.

Present the evidence to a sponsor: the person who decides whether the pilot continues or gets funded, who may differ from the operator. Ask for an explicit continue, revise, or stop decision. Record the decision, its owner, the next action, and when to revisit the decision: a date or an evidence threshold, such as “after 50 assisted tickets with no missed escalation.” A revise decision always needs one. If no sponsor is available, role-play it and label it as simulated.

**Done when** a manager could tell which numbers came from a measurement and which came from an assumption, and you have a recorded sponsor decision with an owner, a next action, and a revisit date or evidence threshold.

**Primary:** [Guide · Varick, Days 22–30](https://learn.varickagents.com/fde-in-30-days)

### Day 29 — Rehearse two demos

For an engineer, show the input boundary, evidence lookup, output validation, and one failure trace. For an operations manager, show the original task, the assisted workflow, a correction, and what the pilot measured. Keep both demos short and use the same synthetic cases.

**Done when** you can answer “What happens when it’s wrong?” for either audience.

**Primary:** [Guide · Varick, Communicate and defend](https://learn.varickagents.com/fde-in-30-days)

### Day 30 — Finish the case study

Write one page covering the user and problem, workflow map, pilot scope, design, evaluation results, feedback, and remaining questions before broader rollout. Include one diagram or trace, one results table, and one concrete change driven by feedback. Link a short demo if you recorded one.

**Done when** a reader can follow your work from discovery through evaluation and explain what changed because of the pilot.

**Primary:** [Guide · Varick, Final checkpoint](https://learn.varickagents.com/fde-in-30-days)

## Optional follow-on — Practice a deployment

1. **Authenticate to a sandbox API.** Use a test account and least-privilege credentials to read a synthetic ticket. Handle expired credentials and denied access. Load secrets from the environment locally and use the hosting platform’s secret storage for deployment.
2. **Write a data-handling note.** Record which fields enter the application, which reach the model provider, what gets logged, how long records are kept, and who can access or delete them. Walk one synthetic ticket through the flow.
3. **Deploy and observe the sandbox.** Containerize the NestJS service, run it privately in an environment you control, and add a trace across the request and model call. Verify that a simulated dependency outage triggers an alert and that the operator can fall back to manual triage.

**Primary:** [Book chapter · Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) for alerts · [Reference · OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) for trace fields · **Follow-up:** [Video · The Full Stack, LLMOps](https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/llmops/)

## Optional follow-on — Broaden your practice

Choose one exercise at a time after the pilot.

- **Embedding-based retrieval.** Build a set of 15–30 passages with outdated copies, near-duplicates, and irrelevant documents. Compare keyword and embedding search on the same labeled queries. Report both first-result accuracy and whether a supporting passage is in the top three. **Primary:** [Article · Anthropic, Contextual retrieval](https://www.anthropic.com/research/contextual-retrieval) · **Follow-up:** [Guide · OpenAI embeddings](https://developers.openai.com/api/docs/guides/embeddings)
- **Model grading.** Give a model the Day 16 rubric and have it grade outputs you have already scored by hand. Compare agreement, inspect disagreements, and keep human review for judgments the model grades inconsistently. **Primary:** [Article · Hamel Husain, Using LLM-as-a-Judge for evaluation](https://hamel.dev/blog/posts/llm-judge/) · **Follow-up:** [Article · Applied LLMs, LLM-as-judge is not a silver bullet](https://applied-llms.org/#evaluation-monitoring)
- **Model comparison.** Run two models on the same held-out tickets using the same prompts and tools. Compare routing, escalation, latency, and cost per ticket. Record the model versions and any settings you had to change. **Primary:** [Article · Applied LLMs, Working with models](https://applied-llms.org/#choose-the-smallest-model-that-gets-the-job-done)
- **Model Context Protocol (MCP).** Use an MCP client and a local server to expose the existing read-only runbook lookup. Trace a tool call and compare it with the direct lookup from Day 7. **Primary:** [Guide · Model Context Protocol introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- **Document extraction.** Extract fields from synthetic invoices into a schema. Include missing or conflicting fields and score field accuracy and appropriate escalation. **Primary:** [Tutorial · OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- **Interview practice.** Ask a colleague to role-play a logistics customer who says, “We want to use AI in operations.” Ask discovery questions, propose one measurable pilot, and explain which requests you would defer and why. **Primary:** [Book (paid) · Rob Fitzpatrick, The Mom Test](https://www.momtestbook.com/)

## Further reading

- **Book · Chip Huyen, *AI Engineering* (O’Reilly, 2025).** A broad reference on evaluation, retrieval, agents, and deployment.
- [Article · Applied LLMs, What We’ve Learned From a Year of Building with LLMs](https://applied-llms.org/). Read the full piece once you finish Week 2.
- [Article · Hamel Husain, Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/). Read the full piece before Week 3.

## Paid courses after the workbook

FDE courses appeared in 2025–2026. Quality varies, and there is no official FDE certification: employers screen mainly on production experience and projects you can demonstrate. Finish this workbook first. Pay for a course only for what self-study cannot provide: live practice on customer conversations and an instructor who reviews your work. Ask your employer about a learning budget before paying yourself.

Prices and dates were checked in December 2026. Confirm them on the course page before enrolling.

| Course | Format and price | Fits when | Notes |
|---|---|---|---|
| [Product School · Forward Deployed Engineering Certification](https://productschool.com/courses/forward-deployed-engineering-certification) | Live, 3 weeks, six 2-hour sessions, about 20 students. $2,999. Cohorts Jan 23 – Feb 6, 2027 and Feb 25 – Mar 16, 2027. | You want practice on the customer side: diagnosis, embedding in a workflow, security approvals, staged rollout, and handover. | Recommended next step. Requires shipping production code and is not an introduction to LLMs, so take it after the workbook. Ends with a graded practical on an unseen case. |
| [Product Faculty · Forward-Deployed AI Engineering](https://productfaculty.com/courses/forward-deployed-ai-engineering/) | Live, 4 weeks. Next cohort Mar 8 – Apr 3, 2027. Included in a $5,000/yr fellowship; single-course price not confirmed. | You want the role and customer perspective from a former Palantir FDE. | No coding required, so it is less technical than this workbook. |
| [Parlance Labs · AI Evals for Engineers & PMs](https://maven.com/parlance-labs) | Live cohort on Maven. Reported at $4,200–$4,500. | Evaluation and error analysis remain your weakest area after Week 3. | Not FDE-specific. Taught by Hamel Husain and Shreya Shankar, whose free material Week 3 already uses. |

Other cohort courses with “Forward Deployed” in the title exist on Maven and elsewhere, including 8–12 month programs. They have not been vetted here. Skip standalone FDE certification exams, which carry little weight with employers.

## Reusable worksheet

| Field | Record |
|---|---|
| Workflow observation | Who was there, what happened, and which details are assumptions |
| Evaluation case | Ticket, expected decision, acceptable sources, required review |
| Run evidence | Model and prompt version, decision, citation check, duration, token usage |
| Operator feedback | Observed behavior, correction, and change to try |
| Case study result | Baseline, measured pilot outcome, sample size, and limits |

Start with Days 1 and 2. A 20-minute conversation or role-play and the seven starter tickets are enough to begin before setting up an API account.
