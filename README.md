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

