# NEXUS — AI chatbot QA case study

**Mikolaj Smajdor · Personal project · December 2026**

NEXUS is a private AI assistant prototype. This public-facing portfolio package is a sanitized account of its product design, manual QA and AI response evaluation. It is not the application source code and is not a clinical or commercial product.

## My role

- Defined requirements, acceptance criteria, user flows and priorities.
- Designed test scenarios, reproduced incorrect AI behavior and reviewed fixes.
- Collaborated with ChatGPT and Codex on AI-assisted implementation and verification; I did not independently write the application code.

## Problem and response

A chat-only assistant must not claim to have performed a shopping-list or calendar action it cannot execute. In a comparative evaluation of 12 model responses to six synthetic situations, both variants produced an unsupported action confirmation in one case. A separate local test build was updated to intercept recognized unsupported requests and misleading confirmations without intercepting ordinary discussion.

## Verification

A local rerun on December 24, 2026 returned **7 passed, 0 failed** test-runner entries across five test files. The tests use fictional fixtures, in-memory state and mocked model calls. This is not a general benchmark against other AI products.

- [QA test matrix](QA-MATRIX.md)
- [Sample defect report and regression](DEFECT-NEX-001.md)
- [Recorded test evidence and limits](TEST-EVIDENCE.md)
- [English portfolio report](NEXUS_QA_Portfolio.pdf)

## Privacy and scope

No private conversations, user history, private API credentials, server configuration or application code is included. This package documents the QA process; it cannot start the full assistant. The latest chat-only candidate has not been deployed publicly. Real-device and independent user validation remain outstanding.

**Contact:** via Upwork.



### Evolution: NoRole (working title)

Within three weeks of the original NEXUS project, the AI-assisted prototype shifted from a general assistant toward a minimalist, private PL/EN web app with a PWA design for voluntary self-reflection, not diagnosis. The newer build adds optional password-encrypted local history (off by default), quote search and encrypted import/export. Validation used 5,004 fictional messages, 27/27 browser regression checks and 11/11 landing-page checks. In an initial 20-scenario conversational adaptability evaluation, 16 passed and 4 partially passed, with no critical failures observed in that sample; targeted retests improved three of the partial cases. These are separate, scoped prototype evaluations, not production or clinical validation. The project is intended to be free to use, without advertising or collecting chat histories for the creator. No private conversations, code, deployment URL or provider-retention claims are disclosed.


### NoRole 4.6 — private deployment and Android validation (25 December 2026)

This milestone updates the earlier device-validation status above. The AI-assisted bilingual prototype is privately deployed; it is not publicly released. The current build retains optional encrypted local history, quote retrieval, encrypted import/export, explicit consent before sending text to the model, and controlled request limits.

- **63/63 technical checks** passed using synthetic fixtures and mocked model calls (49 regression checks and 14 reflection scenarios).
- **3/3 targeted real-model retests** passed manual review against the specified criteria for distinguishing thoughts, assumptions and actions, including actual interpersonal impact. These are narrow retests on fictional input, not a general model benchmark.
- **Physical Android verification:** Chrome and installed standalone PWA on a Redmi device. Secure context, responsive layout, manifest/icons, API availability and rejection of a synthetic request without consent were checked. No real AI call was made in the mobile technical checks.
- iOS, independent-user testing, broader safety and privacy review, and a public rollout remain pending.

The original NEXUS materials above are kept as historical project evidence. No private conversations, credentials, deployment address, or production source code are published.


### NoRole 4.44 — offline QA milestone (30 December 2026)

The latest candidate is an offline test build, separate from the private deployed prototype. I refined requirement and acceptance criteria around conversational adaptability, user autonomy, privacy and handling sensitive situations, using fictional examples and preliminary external feedback.

- 34 fictional scenario contrasts reviewed (17 local and 17 mock).
- 17 regression suites and four implemented corrections in the offline candidate.
- 25 further semantic evaluation scenarios prepared for subsequent testing.

These are scoped local and simulated checks; they do not establish live-model performance for this candidate, clinical effectiveness, or independent privacy/security approval. Real-model validation and broader device and independent-user review remain pending. Production was not changed and there is no public conversational release. Historical test results above refer to earlier builds.
