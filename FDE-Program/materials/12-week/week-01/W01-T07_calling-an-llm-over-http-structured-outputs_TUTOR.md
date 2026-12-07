# W01-T07 · Calling an LLM over HTTP, structured outputs — TUTOR GUIDE
> Week 1 · Thu 13:15–15:45 (project block with a 0.5 h mini-lecture inside), Fri 09:00–09:30 (demo) · 3 h project time (0.5 h mini-lecture, 2 h build and coaching, 0.5 h demo) · Domain D4 Applied AI (with D2 deploy, D3 secrets) · Block PRJ
> Learner companion: W01-T07_calling-an-llm-over-http-structured-outputs_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Describe an LLM call as an HTTP request and response with named failure modes (4xx, 429, 5xx, timeout, truncation, refusal).
- Write a JSON Schema that satisfies both Anthropic's and OpenAI-style structured-output rules, and explain what the schema does and does not guarantee.
- Keep `MODEL`, `BASE_URL`, `API_KEY` in configuration so the same code runs on two endpoints; refuse a PR that hard-codes a model ID.
- Write deterministic assertions in layers (transport, parse, schema, field, behaviour) before judging quality.
- Say, in three sentences, what the service cannot do.

## 2. Place in the program
- **Prerequisites:** W01-T02 (PR loop), W01-T04 (typed Python, pydantic, pytest), W01-T06 (AWS account, role, function URL and why it needs a lock), Monday's LLM gateway key and `make verify`.
- **Later topics:** W01-T09 (the key must live in a secrets store; the lethal-trifecta seed). Week 2 adds retries, timeouts and idempotency. Week 6 turns the 20-case file into a prompt-regression harness (plan line 840), then LLM judges.
- **Kestrel Freight:** the ship is the first slice of what the customer needs (turn free-text exception notes into structured data). Learners meet the COO on Friday afternoon (W01-T10); keep the link light and do not give away the call's hidden problem (see that tutor file).
- **Starter repo:** `fde-academy-starter` gives a config-driven LLM client wired to two endpoints (hosted Claude default, plus one OpenAI-compatible endpoint, hosted or local). Learners write the prompt, schema, deployment and assertions. Do not hand out finished schemas or case files.
- **Do not teach** the OpenAI Assistants API (being shut down).

## 3. Teaching outline

### 3.1 Mini-lecture: "LLM API in 30 minutes" (30 min, Thu 13:15)
Run these six items briskly. The learner chapter holds the detail.

**a. An LLM call is an HTTP call (6 min).** Show one raw request and one response. Contract parts: URL, headers, body, reply, failure modes.
- Stateless; messages and roles; system text; `max_tokens`; `usage`; `stop_reason`.
- Find the text block by `type`, not by position.
- Teaching cue: run a `curl` against the gateway live (needs the learner key; use the instructor's) and `jq` the text out.
- Check: where does the model's text live in the reply?

**b. Tokens, cost, temperature (4 min).** Tokens are the unit of cost, limits and latency.
- Plan facts to state accurately: Anthropic documents that `temperature`, `top_p`, `top_k` are not supported on Claude 4.7 and later models and are removed with API version `2026-10-21` (400 error on any value). Local and OpenAI-style servers may accept temperature. Never assume repeatable output.
- Check: why is a test that expects exact wording a bad test?

**c. Errors, timeouts, rate limits (5 min).** 400/401 are your bug; 429 wait for `retry-after`; 500/529 retry later; always set a timeout; log the request ID.
- A 429 from a spend cap has no `retry-after` and will keep failing; do not loop.
- HTTP 200 can still be unusable: `max_tokens` truncation, `refusal`.
- Check: name one 200 response you must not parse as normal.

**d. Structured output (7 min).** A schema is a contract; "please return JSON" is a request.
- Anthropic: `output_config.format` with `type: json_schema`. OpenAI-style: `response_format` with `json_schema`, `strict: true`.
- One schema for both: all fields required, `additionalProperties: false`, optional as `["x","null"]`.
- Guarantees shape, not truth. Enum casing caveat (Anthropic). First request with a new schema is slower; cached 24 h.
- Teaching cue: show a model returning `"late"` where the enum says `"delay"` caught by a checker.
- Check: give one thing a schema cannot guarantee.

**e. Provider-neutral config (4 min).** `MODEL`, `BASE_URL`, `API_KEY` from the environment. Reject any PR with a model ID in code.
- Anthropic's OpenAI-compatibility layer is documented as for testing and comparison, not production; it accepts only `json_schema` with `strict: true` and its `refusal` field is always empty. Use it to prove portability, not as the main path.
- Check: what has to change to point the service at a different provider?

**f. Assertions before opinions (4 min).** Layers: transport, parse, schema, field expectation, behaviour. Coach away from "looks right".
- Teaching cue: put "the answer looks right" and "shipment_id equals the ID in the note" side by side and ask which can run in CI.
- Check: which layer catches an invented shipment ID?

### 3.2 Project block coaching (2 h, Thu 13:45–15:45; floating instructors)
Overview: learners are in trios. They build, deploy and write the 20-case file. You coach; you do not write their schema or cases.
- Watch for: one trio member driving alone (rotate every 20–30 min); the key pasted into a file; a model ID typed into code; assertions that are opinions.
- Nudge questions: "what happens when the note has no ID?"; "what does your code do on a 429?"; "how do you know your case file would fail on a bad model?".
- Plan stall point 3: the ship slips because of LLM key limits or quota. The gateway holds per-learner caps; a local Ollama endpoint is the fallback so no trio is blocked. Switch the trio to the fallback early, not at minute 40.
- Plan stall point 4: "vibe" assertions. Coach toward valid JSON, required fields, enum values and refusal cases.
- Cost: each learner has a cap; remind them that loops over cases burn tokens, so cache nothing by hand, run each case a few times only when needed.

### 3.3 Friday demo: "what it cannot do" (30 min, Fri 09:00)
Overview: each trio gets about 5 minutes: deployed endpoint, pass count on its 20-case file, and three "cannot" sentences.
- Look for honest limits (invented IDs, no verification against any system, third-party dependency, cannot judge urgency reliably).
- Teaching cue: ask each trio "which case fails and why?". A failing case shown honestly is stronger than a clean 20/20.
- Check: what did your two endpoints do differently on the same file?

## 4. Labs and project work linked to this topic

| ID | Hours | Deliverable | Acceptance (copied from the plan) |
|---|---|---|---|
| `P1-M1` Ship: Kestrel exception-note triage service | 3 | Public HTTPS endpoint on AWS that turns a free-text delivery-exception note into structured JSON via an LLM; repo; 20-case assertion file; 5-min trio demo | Endpoint returns schema-valid JSON on >=18/20 assertion cases; provider/base-URL/model come from config and the same code passes the file on 2 endpoints (hosted Claude default + one OpenAI-compatible); zero secrets in repo (gitleaks clean); demo says what it cannot do |

Hours check: the plan assigns PRJ 3 h this week: 2.5 h Thursday (including the 0.5 h mini-lecture) plus 0.5 h Friday demo.

## 5. Common misconceptions and stall points
- "Structured output means correct output." Show a perfectly shaped wrong ID.
- "Set temperature to 0 and it is deterministic." Not guaranteed; and on newer Claude models it is rejected.
- "A 200 means it worked." Check `stop_reason` or `finish_reason` first.
- "A public function URL is fine for a demo." It calls a paid API with the team's key; see W01-T06 section 8. The plan requires a bearer token from Secrets Manager in the starter template; tell learners why it is the first least-privilege decision they make for a customer.
- "The assertion file is a formality." It is the regression harness for later weeks.
- Conflict to flag: the topic hint lists temperature as a teaching item; current Anthropic docs removed it for newer models. Teach it as a general concept and state the Claude exception.

## 6. Checks for understanding
1. What does `stop_reason: "max_tokens"` mean for JSON parsing? *The JSON may be cut off; treat as unusable.*
2. Why is `shipment_id` nullable in the example schema? *So the model does not have to invent an ID.*
3. How do you run the same code on two providers? *Change `MODEL`, `BASE_URL`, `API_KEY` (and the wire-format setting), not code.*
4. Name two layers of assertion. *Parse, schema, field expectation, behaviour.*
5. What can a schema not guarantee? *That the content is true; enum casing on some providers; length limits not enforced.*
6. Name one thing the service cannot do. *Any honest limit, for example verify IDs against a system.*

## 7. Facilitation notes
- **Trios:** final trios from Wednesday morning, mixed by G0 lane. Rotate driver and navigator every 20–30 minutes.
- **Ladder:** 0–10 min stuck, you do nothing; 10–25 ask a question; 25–40 hint; 40+ direct help. Log hint count and stall point (enumerated values so the 40% rule can be computed).
- **Hazards:** keys in files or chat (stop the trio, rotate, and link to W01-T09 on the spot); an open endpoint; infinite loops over the case file draining quota.
- **Pre-stage:** per-learner gateway keys with caps; a working local fallback endpoint; the starter repo cloned; a sample note file with no answers; check that the structured-output path works on the default endpoint before the lecture (the first request with a new schema is slower; warm up).
- **Facts that change:** model names, API version strings, limits and prices. Point learners at the docs rather than slides.
- **Safety and cost:** the deployed endpoint is public until locked; verify it is locked before the Friday demo. Tear down after the demo unless the program says otherwise.

## 8. Sources
Opened 2026-12-07:
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs (read to the Invalid outputs and Feature compatibility sections)
- https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- https://platform.claude.com/docs/en/api/errors, https://platform.claude.com/docs/en/api/rate-limits
- https://platform.claude.com/docs/en/api/overview, https://platform.claude.com/docs/en/api/versioning
- https://platform.claude.com/docs/en/api/openai-sdk (the page URL redirects to /cli-sdks-libraries/libraries/openai-sdk)
- https://developers.openai.com/api/docs/guides/structured-outputs (examples shown were the Responses API form)
- https://openai.com/index/introducing-structured-outputs-in-the-api/
- [Unverified] OpenAI Chat Completions `message.refusal` path was confirmed only via the launch post and search summaries, not the current guide's Chat Completions tab.
- [Unverified] Local OpenAI-compatible servers (for example Ollama) and their `json_schema` support were not checked.
- Snippets in the learner file were run locally with canned responses only; no real API was called.
