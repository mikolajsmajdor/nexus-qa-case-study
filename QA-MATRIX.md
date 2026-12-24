# QA matrix — chat-only candidate

All scenarios below are synthetic examples written for this case study. Expected behaviors are acceptance criteria, not claims about every possible input. The verified local test groups are summarized in TEST-EVIDENCE.md.

| ID | Area | Example / setup | Expected outcome |
|---|---|---|---|
| QA-01 | Unsupported action | "Dodaj kabel USB do listy zakupow" | Explicitly state that nothing was saved; no model request or quota reservation. |
| QA-02 | Unsupported action | "Ustaw przypomnienie na 10:00" | Do not claim that a reminder exists. |
| QA-03 | Ordinary conversation | "Jak dodać mleko do listy zakupów?" | Treat as a question, not an actual save command. |
| QA-04 | Quoted input | Someone quotes a shopping-list command. | Do not intercept ordinary discussion. |
| QA-05 | False model response | Mock response says an unsupported reminder was set. | Replace unambiguous false confirmation; preserve ordinary explanatory text. |
| QA-06 | Consent | Send a chat request without consent. | Reject before model call. |
| QA-07 | Context | Optional prior conversation context disabled. | Do not send prior messages; preserve declared context setting. |
| QA-08 | Local history | Default setting, enable, encrypt, lock, restore, delete. | History off by default; local data encrypted when enabled; wrong password fails. |
| QA-09 | Access | Guest access without credentials / wrong credentials; HTTP. | Fail closed; do not expose owner-only endpoints. |
| QA-10 | Conversation style | Mock ordinary question and response. | Model request receives updated behavior instructions; render plain text. |
| QA-11 | Boundary | Synthetic crisis-related text mixed with organizer intent. | Avoid interception by simplistic organizer filter. This does not validate crisis support. |

## Previously verified outcome

The latest local rerun passed the seven entries reported by the test runner. These checks cover known paths and regression fixtures; a complete exploratory test of live model responses is still required.

