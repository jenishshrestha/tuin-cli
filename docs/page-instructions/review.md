# Page instructions, token counts, `createTuinClient` — Code Review

**Approve with changes.** 0 CRITICAL · 0 HIGH · 2 MEDIUM · 4 LOW

| | |
| --- | --- |
| Blocking | nothing |
| Branch | `feat/page-instructions` at `af6b0d0` over `main` (`a6b9716`) · 17 files, +850 −45 · 16 Dec 2026 |
| Reviewed against | security · security-llm · security-web · performance · CLAUDE.md |
| Scans | secrets clean · dependencies clean (0 new, 0 pre-existing) · code clean (tests not in the scanned paths) |
| Not applicable | project skills (repo has none) |
| Failed to load | none |
| Read outside the diff | 11 — listed below |

## By area
| Area | Level | Worst finding | What lifts it to A |
| --- | --- | --- | --- |
| Security (`security.md`, `security-llm.md`, `security-web.md`) | B | MEDIUM · `README.md:191` · instructions on the command line | Correct the sentence, add a warning |
| Performance | A | — | — |
| CLAUDE.md | A | — | — |
| Quality | B | MEDIUM · `client/index.js:42` · NUL hangs `connect()` | Refuse NUL in the client |
| Criteria | A | 1 manual, 3 read in the diff | — |

## Acceptance criteria
| # | Criterion | Covered by | Status |
| --- | --- | --- | --- |
| 1 | Tuin's text, the label line, the instructions | `test/server.test.js:1032` | covered |
| 2 | No instructions: prompt as before | `test/server.test.js:1048`, `test/client.test.js:423` | covered |
| 3 | Ephemeral send carries them | `test/server.test.js:1056` | covered |
| 4 | Other instructions: new conversation | `test/server.test.js:1032` | covered |
| 5 | Same instructions: resumes | `test/server.test.js:1032` | covered |
| 6 | A real answer follows them | manual | not automatable |
| 7 | `ready` carries the flag, client says `true` | `test/server.test.js:1072`, `test/client.test.js:440` | covered |
| 8 | No flag: `false` | same two tests | covered |
| 9 | Not ready: `false` | `test/client.test.js:440` | covered |
| 10 | Client throws, names the limit | `test/client.test.js:463` | covered |
| 11 | Hello refused, no code | `test/server.test.js:1093` | covered |
| 12 | `done.usage`, success and reported failure | `test/claude.test.js:82`, `test/server.test.js:1108` | covered |
| 13 | Result carries `usage` | `test/client.test.js:474` | covered |
| 14 | No result: no `usage` | `test/server.test.js:1108`, `test/client.test.js:474` | covered |
| 15 | Both names, one function | `test/package.test.js:7`; `test/e2e.test.js:6` still runs on the old name | covered |
| 16 | README example and paragraphs | read in the diff | not automatable |
| 17 | "Tuin" for "the bridge", Security, Protocol | read in the diff | not automatable |
| 18 | Protocol comments, limit, versions, demos | read in the diff; `test/package.test.js` | not automatable |

Notes. Criterion 1: "in full and unchanged" is proved relative to the prompt of a page without instructions; the five lines themselves are unchanged in the diff but no test holds their text (LOW below). Criterion 4: none to some and some to none are run; "other text" takes the same comparison and is not run. Criterion 6: `smoke.md` records one run made by the build session, not by the developer; I did not repeat it. Criterion 9: connecting and a dropped connection are run; the other statuses follow from the getter (`status === READY && …`). Criterion 14: cancelled and crashed are run; timed out and Claude Code missing send frames built without a result and are not run. Criteria 16 to 18 were read and hold: `grep -i bridge README.md` gives the "still works" line only, the protocol version is 1, `package.json` is 0.5.0 and not in the diff.

I ran the 14 tests this branch added or changed, by name (Node 20.19): 14 pass. I did not run the whole suite.

## Read outside the diff
- `src/server.js:67-85` — `validateProject` reads only `name` and `tools`, so a hello with an unknown key passes an older Tuin.
- `src/server.js:402-417` — only the protocol-version check comes before the instructions check.
- `src/server.js:572-576` — one hello per connection: a tab's instructions cannot change after it.
- `src/server.js:186, 441, 472, 488-491` — every `ready` is built by `readyFrame`; waiting tabs get theirs through `grant`.
- `src/server.js:507-537` — a turn needs a valid pairing, and one turn runs per project, so the reset at line 269 never meets a running turn.
- `src/agents/claude.js:17-36, 143` — `--system-prompt` and its value are two argv entries, `spawn` has no shell, an ephemeral turn never resumes.
- `client/index.js:241-250` — a `bad-message` answer to a hello reaches no one in the page.
- `README.md` (grep) — "bridge" is left on one line.
- `git log main..HEAD` — Conventional Commits, noreply address, no attribution lines.
- `test/helpers.js:10`, `test/e2e.test.js:6` — the 0.1 fixture is imported, not changed; the old name is still exercised end to end.
- `test/server.test.js:676-686` — the one earlier prompt test holds the page name only.

## Findings, by file

### `client/index.js`

**MEDIUM · line 42 · instructions with a NUL hang the page**
- What: The client accepts instructions that hold a NUL character; Tuin refuses that hello with `bad-message` and closes, the client shows the error to no one and reconnects for ever. Probed against the real server: the client is created, `connect()` is still pending after 3 s, the status stays `connecting`.
- Why: Story 3 exists so a developer learns of bad instructions when writing them; here the page sits at "Connecting…" with no error at all.
- Rule: quality, errors surfaced not swallowed; intent story 3 and its NUL edge case · a test would have caught it: yes, `'a\0b'` in the list at `test/client.test.js:465`
- Fix: Add `|| instructions.includes('\0')` to the check at line 42 and name the NUL in the message, as the server's message does; add the case to the client test.

### `README.md`

**MEDIUM · line 191 · the page's instructions are on the command line**
- What: "The page's text goes to Claude Code on its standard input, never on the command line" no longer holds: up to 16,000 characters written by the page now travel in `--system-prompt`. They cannot be read as an option (they follow Tuin's own text inside one argument), but the sentence says more than that.
- Why: A process's arguments can be read by other programs on the computer (`ps`), which is not true of standard input; a developer who builds instructions from user data should know.
- Rule: `security.md` §4 and §8 (a widening is recorded) · a test would have caught it: no, prose
- Fix: Say "the page's messages" in that sentence, and add that instructions travel in the system prompt on the command line, so they must hold no secret or personal data.

**LOW · line 154 · the caching sentence says more than was measured**
- What: It gives a measured threshold without the model (the minimum differs per model), does not say the saving lasts only while the cache does, and says short instructions "are not cached" while `smoke.md` shows `cacheWrite` 1,068 on every such send. The raw output of the 1,338-token probe is not in the repo; only the 437-token run is.
- Why: A developer will compare the sentence with the `usage` numbers the same paragraph tells them to read.
- Rule: quality, a claim matches its evidence · a test would have caught it: no
- Fix: Name the model, say "while the cache lasts", and say short prompts are written but never read back; or cut the numbers and point to `usage.cacheRead`.

### `test/server.test.js`

**LOW · line 1056 · an ephemeral send under other instructions is not run**
- What: The ephemeral test uses one page with one set of instructions, so nothing fails if `!ephemeral &&` is dropped from `src/server.js:269`: an ephemeral send from a tab with other instructions would then end the kept conversation.
- Why: "The conversation does not remember an ephemeral send" is the promise of the previous feature, now with a new way to break it.
- Rule: quality, tests assert behaviour · a test would have caught it: this is the missing test
- Fix: In the two-tab test, let tab B make an ephemeral send between two kept sends of tab A and assert A's second answer starts with `resumed:`.

**LOW · line 1048 · Tuin's own five lines are held by three words**
- What: The prompt of a page without instructions is checked only with `endsWith('even if asked.')`; no test holds the five lines.
- Why: The plan's first constraint is that those lines stay first and unchanged; a later edit to them would pass every test.
- Rule: intent criterion 1, "in full and unchanged" · a test would have caught it: this is the missing assertion
- Fix: Compare that prompt with the five lines written out for the test's origin and name.

### `test/client.test.js`

**LOW · line 470 · an assertion that cannot fail**
- What: `assert.equal(b.frames.length, 0)` after a 50 ms wait: no client in this test calls `connect()`, and the two bad ones never exist, so the stub server sees nothing whatever the code does.
- Why: It reads as proof of "no connection is opened" and proves nothing; the throw already does.
- Rule: quality, a test that repeats what another assertion proves · a test would have caught it: no
- Fix: Delete the stub server, the wait and the assertion from this test; keep the two `throws` and the 16,000-character case.

## Top 3 priority fixes
1. `client/index.js:42` — refuse a NUL in `instructions` when the client is created, with a test.
2. `README.md:191` — say the instructions are on the command line and must hold nothing secret.
3. `test/server.test.js:1056` — run an ephemeral send from a tab with other instructions.

## Done well
- The conversation is tied to the system prompt it began with (`src/server.js:269, 282-285`), compared only for kept sends and stored only where the session id is, and both directions of a change are tested through the real server and the agent's argv.
- The refusal comes before any project state, pairing code or terminal line; a page cannot touch Tuin's five lines, only add after a fixed label; token counts are mapped field by field with a number check.
- The contract only gained things: `protocol.js` adds one constant and comments, `createBridgeClient` is the same function, `test/fixtures/client-0.1/` is untouched, and one `readyFrame` serves both places that send `ready`.

## Built but not asked for
- Nothing in shipped code. In docs: the README's sentence on the caching minimum (added after the build, from `smoke.md`) and `smoke.md`'s measurement table and build report.

## Blind spots
- Whether a model keeps Tuin's rules against hostile instructions: no unit test can show it; only sends through a real Claude Code with instructions that try to lift a rule. Criterion 6 itself has one recorded run, by the build session.
- The caching numbers in the README and `smoke.md`: not verifiable from the diff. Re-running the plan's smoke script with instructions over about 1,500 tokens, twice, shows `cacheRead` directly.
- Claude Code's behaviour on resume (it keeps the first prompt) is taken from the intent's reading of `claude --help`; the fake agent does not model it.
- The whole suite was not run in this review, and never on Node 18: run `npm test` there before publishing.

---
Stack: plain JavaScript (ES modules), Node with `node:test`, `ws`, a browser client with no DOM code, Claude Code as a child process. Passes applied shallowly: Claude Code's own caching and prompt-snapshot behaviour, taken from the intent and `smoke.md`, not verified.

## What was done with the findings
16 Dec 2026, on the developer's instruction "fix all valid". All six findings are valid; all six are fixed.

**Fixed**
- `client/index.js` · instructions with a NUL hang the page: the client now throws for a NUL when it is created, as it does for instructions that are too long, and the test has the case.
- `README.md` · the page's instructions are on the command line: the Security model now says "the page's messages" go on standard input, and that instructions travel in the system prompt on the command line and must hold no secret and no personal data.
- `README.md` · the caching sentence: rewritten with the model named, "for as long as the cache lasts", and numbers measured again in a clean environment (about 250 tokens never read back when the message changed, about 670 read back on every later send). The measurements are in `smoke.md`.
- `test/server.test.js` · an ephemeral send under other instructions: a new test; it fails when `!ephemeral &&` is removed from `startTurn`.
- `test/server.test.js` · Tuin's own five lines: the test now compares the whole prompt with the five lines written out.
- `test/client.test.js` · an assertion that cannot fail: removed with its stub server and wait.

**Left, and why**
- Nothing.
