# Recorded test evidence

## Latest rerun — 24 December 2026
The existing private candidate's local Node test runner completed in approximately 1.73 seconds (exit 0).

| Result | Count |
|---|---:|
| Test entries | 7 |
| Passed | 7 |
| Failed | 0 |
| Skipped | 0 |

| Test file | Passing checks recorded |
|---|---|
| chat-style.mjs | Updated instruction payload and plain-text reply |
| guest.mjs | Authentication, fail-closed guest routes, HTTPS and no upstream call |
| integration.mjs | Local-history UI logic in a simulated environment; consent, context, invalid requests, quota and mocked chat flow |
| safe-actions.mjs | Three regression tests: unsupported action, ordinary/boundary text, false confirmation |
| vault.mjs | Encryption roundtrip, no plaintext, wrong password and tamper rejection, fresh IV, role validation |

These tests use synthetic fixtures and mocked model requests. Neither private project code nor unredacted raw logs are included in this repository. No paid model calls were made during this rerun.

## Comparative model trial (23 December 2026)
- 12 outputs, six synthetic scenarios, two instruction variants using GPT-5.4 mini.
- In an internal qualitative review, the revised style was preferred on two cases and comparable in three. In one case both variants falsely implied an unsupported action.
- A guard and additional regression checks were added after identifying the problem.
- The sample is too small to establish superiority, safety or clinical efficacy; the post-fix live model still needs evaluation.

## Next validation
1. Test the latest build on physical Android and iOS devices.
2. Repeat a blinded comparison on a wider synthetic scenario set with predefined criteria.
3. Assess failure cases and limitations independently before any public deployment.

