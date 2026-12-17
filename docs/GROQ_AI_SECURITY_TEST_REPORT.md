# KKTR Stores Groq AI Security and Stress Test Report

- **Date:** 2026-10-28 (Africa/Accra)
- **Repository:** Anaase-Tech/KKTR-STORES
- **Branch:** `codex/groq-security-stress`
- **Starting SHA:** `41c4e1975fa52bb94f8090e3cafa9a0a8ac35bdc`
- **Final SHA:** `41c4e1975fa52bb94f8090e3cafa9a0a8ac35bdc` (local changes are uncommitted)
- **Groq configuration:** Not live-configured. No Groq key was supplied, created, or used. Provider calls in tests are mocked.

## Change summary

The former `AIModule` called Anthropic directly from the browser, sent `anthropic-dangerous-allow-browser: true`, and built prompts from client-side Firestore listeners. This patch removes that request path and those AI listeners. The browser now invokes the authenticated Firebase callable `askStoreAssistant` through the existing `callBackend` helper.

The callable binds `defineSecret('GROQ_API_KEY')` only to itself and calls Groq's Chat Completions endpoint on the server using `fetch`. Model `llama-3.3-70b-versatile` was selected from Groq's documented production models. Groq's docs describe the endpoint as `POST https://api.groq.com/openai/v1/chat/completions` and list this model as a production model: [Groq supported models](https://console.groq.com/docs/models), [Groq API reference](https://console.groq.com/docs/api-reference).

The callable requires an active profile from the existing `getCallerProfile` checks (not disabled, current `sessionVersion`) and requires `approved === true` with role `admin`, `coo`, or `store_manager`. It uses the existing transactional `_securityRateLimits` infrastructure at 10 calls per UID per minute and fails closed on limiter errors. Client-supplied system prompts, department names, and stock values are ignored. Store Manager requisition reads are filtered to the profile department; Admin and COO requisition reads are limited to pending records. Every query is limited to 25 records and selects only fields needed by the assistant. Field text is clipped to 80 characters, numeric values outside 0–1,000,000,000 are treated as unavailable, and serialized context is capped at 24,000 bytes.

The server prompt treats question/history/record contents as untrusted, says the assistant is read-only and has no tools, requires uncertainty to be stated, and says when context is unavailable or partial. History is limited to four role-checked user/assistant messages of at most 500 characters each; question text is limited to 1,500 characters. Calls time out after 12 seconds, output tokens are capped at 350, response bodies at 64 KiB, returned text at 4,000 characters, and the callable is limited to four instances with a 20-second function timeout. No retries or operational write APIs are present in the assistant handler.

## Threat model and limits

Protected assets include Groq credentials, user/dept-scoped inventory and requisition records, account/session policy, and stock/requisition write authority. Threats include browser secret extraction, forged client context, stale or unauthorized accounts, cross-department data requests, rate-limit storage failure, prompt injection, upstream error/key leakage, oversized/hung provider responses, and accidental stock/requisition mutations.

Automated tests verify request construction, context filters/field selection, authorization contract, rate-limit behavior, prompt-injection boundaries, error sanitization, timeouts, output bounds, and absence of provider browser calls and provider write tools. This does not prove that a language model will resist every prompt injection or that Firestore indexes, the Firebase callable deployment, Secret Manager binding, production role data, and live rules behave correctly. The model sees only the context assembled by this callable; tests do not load operational data or contact Groq.

Existing `firestore.rules` permits any active profile to read `storeItems` directly. That policy predates this change and was not modified. The AI callable applies the narrower approved-role policy and server-derived requisition scope, but the broad direct client rule remains a separate review item. No Firestore or Storage rule changes were made.

## Test evidence

Executed on Android Termux, `aarch64`, OpenJDK `21.0.11`, Node `v24.17.0`, npm `11.17.0`. The working tree had about 445 MB free before install checks, then less than 400 MB during npm audit attempts. There are no tracked Functions or security-test lockfiles and no installed project dependencies.

**Safest alternative for blocked checks:** run the repository's existing `quality-gate.yml` on a clean Linux runner with its configured Node 20/22 runtimes and sufficient disk. That workflow performs the root locked install/build and generates the currently absent Functions/security lockfiles, installs those exact generated dependencies, runs the Functions checks, and starts Firestore/Storage emulators; it also uploads audit JSON. Preserve those generated lockfiles as review artifacts and commit reviewed lockfiles in a separate change if the project wants reproducible subpackage installs. This local task did not generate or silently add them.

| Command | Result |
|---|---|
| `npm test` | **PASS** — 28 tests, 28 passed, 0 failed, 0 skipped. Includes static AI server-only/secret-binding/read-only guard. |
| `npm --prefix functions test` | **PASS** — 25 tests, 25 passed, 0 failed, 0 skipped (18 assistant tests plus 7 existing password/worker tests). |
| `npm --prefix functions run check` | **PASS** — `node --check` on `index.js`, `passwords.js`, `workers.js`, and `assistant.js`. |
| `node --check tests/production-guardrails.test.cjs && node --check functions/test/assistant.test.cjs && node --check functions/test/passwords.test.cjs && node --check functions/test/workers.test.cjs` | **PASS** — all listed CommonJS test files parsed. |
| `git diff --check` | **PASS** — no whitespace errors. |
| `npm ci` | **NOT RUN** — only about 445 MB was free with no dependencies installed; avoided a partial install that could exhaust Android storage. |
| `npm --prefix functions ci`; `npm --prefix tests/security ci` | **NOT RUN** — neither subpackage has a lockfile; did not silently generate one. |
| `CI=true npm run build` | **BLOCKED** — exited 127: `react-scripts: not found`. Locked install was not attempted because only 445 MB was available and the repo has no installed dependencies; storage did not safely permit a full CRA install. Therefore CI lint and the React/JSX production build were not verified. |
| `npm --prefix tests/security test` | **BLOCKED** — exited 1 before test execution: `Cannot find module '@firebase/rules-unit-testing'`. Its package has no lockfile or installed dependencies. |
| Firebase Firestore/Storage emulator workflow | **NOT RUN** — Firebase CLI is not installed; the security test dependency is absent; no security lockfile exists. Java is present, but this is not emulator evidence. No emulator tests are claimed as passed. |
| `npm --prefix functions audit --json` | **BLOCKED** — exited 1 with `ENOLOCK`; no Functions lockfile exists. |
| `npm --prefix tests/security audit --json` | **BLOCKED** — exited 1 with `ENOLOCK`; no security test lockfile exists. |
| Root `npm audit --json` | **BLOCKED** — sandbox attempt did not return; an escalated retry also produced no JSON/output after more than five minutes and was interrupted. No current root audit count is claimed. The ledger records a historical CI audit result of 65 findings (10 low, 18 moderate, 34 high, 3 critical), which is a prior result and not a fresh audit of this checkout. |

### Mocked stress results

The Functions suite executed 100 simultaneous mocked callable-handler invocations. The mocked provider observed peak concurrency **100**; all 100 resolved, no invocation hung, all answers stayed within 4,000 characters, and sampled peak heap growth was **1,675,776 bytes** in the final run. A separate stress test issued 40 concurrent malformed/aborted provider results; all rejected with sanitized `unavailable` errors and no secret text. A separate limiter test allowed 10 requests and denied request 11 before provider traffic. The suite also tests 12-second timeout abort behavior with a shortened injected test timeout.

This workload calls an in-process mock only. It does not measure Firebase Functions throughput, Firestore contention, real Groq latency, provider quotas, billing, or production memory. No public or production endpoint was load-tested.

## Findings by severity

- **High / fixed in this local patch:** browser-to-Anthropic request and dangerous browser header exposed provider use from the client; replaced with a secret-bound server callable.
- **High/Critical / unresolved dependency risk (historical evidence):** the ledger records a previous audit with 34 high and 3 critical findings (65 total). The current root audit could not return; these advisories have not been freshly confirmed or triaged for this checkout. Treat as an open release blocker until the workflow audit artifact is reviewed.
- **Medium / existing:** `firestore.rules` allows any active user to read the whole `storeItems` collection. The callable itself limits AI access to approved Admin/COO/Store Manager profiles and uses a server-derived context, but broad direct client access remains outside this patch.
- **Medium / unresolved verification:** Functions/security package audits cannot run without lockfiles; the fresh root audit did not complete.
- **Low / informational:** the Firebase web API key remains in the client Firebase configuration. It is public client configuration, not a Groq or server credential; Firebase API-key restrictions and project access still require owner verification.
- **No Groq secret exposure found in the new client path or callable logs:** the key is read only from the bound Secret Manager parameter and is sent only in the server request Authorization header. Provider exceptions/status bodies are not returned or logged.

## Secret setup for an authorized owner

1. Confirm the intended Firebase project and review this patch, role policy, current dependency advisories, and emulator/CI results.
2. In the authorized project, create `GROQ_API_KEY` in Firebase Functions Secret Manager using the Firebase CLI's interactive secret prompt (for example, `firebase functions:secrets:set GROQ_API_KEY`). Enter the value only into that prompt; do not place it in source, `.env`, client variables, shell history, logs, or chat.
3. Deploy only the reviewed Functions callable through the owner's approved release process so that the `secrets: [GROQ_API_KEY]` binding grants it access. This task did not create a secret or deploy anything.
4. After owner-controlled configuration, perform a small authenticated acceptance check with approved role accounts and verify logs contain no prompt, stock data, or credential material. Configure a spending/usage limit before enabling general access.

## Release decision

**NO-GO for production.** The local source and mocked unit coverage are ready for review, but the React build/lint, fresh root dependency audit, Firebase rules emulators, actual Functions deployment/secret binding, role-by-role integration checks, and owner secret setup remain unverified. Groq is not live-configured. Do not treat these local tests as production readiness.
