# Ephemeral sends — Code Review

**Approve.** 0 CRITICAL · 0 HIGH · 0 MEDIUM · 5 LOW

| | |
| --- | --- |
| Blocking | nothing |
| Branch | `feat/ephemeral-sends` at `88085c6` over `main` (`e670892`) · 15 files, +620 −15 · 16 Dec 2026 |
| Reviewed against | security · security-web · security-llm · performance · CLAUDE.md |
| Scans | secrets clean · dependencies clean (0 advisories, none added) · code clean (test files were not in the scanned paths) |
| Not applicable | project skills (repo has none) |
| Failed to load | none |
| Read outside the diff | 10 — listed below |

## By area
| Area | Level | Worst finding | What lifts it to A |
| --- | --- | --- | --- |
| Security (`security.md`, `security-web.md`, `security-llm.md`) | A | LOW · `src/server.js:519` · unrecorded turns | optional: owner's decision |
| Performance | A | — | — |
| CLAUDE.md | A | LOW · commits · author address | optional: re-author before pushing |
| Quality | A | LOW · `test/server.test.js:1010` · half of "kept" asserted | optional |
| Criteria | A | 4 not automatable | — |

## Acceptance criteria
| # | Criterion | Covered by | Status |
| --- | --- | --- | --- |
| 1 | No new file under `~/.claude/projects/` | manual, `smoke.md` step 1 | not automatable |
| 2 | Deltas, steps, tools, cancel, result as any send | `test/server.test.js:982`; elsewhere `:864`, `:908`, `test/client.test.js:423` | covered |
| 3 | Started without `--resume` | `test/claude.test.js:39`, `test/server.test.js:982` | covered |
| 4 | Next kept send continues the same conversation | `test/server.test.js:982` | covered |
| 5 | Kept send after only an ephemeral one resumes nothing | `test/server.test.js:1001` | covered |
| 6 | Same arguments as 0.4.0 without the option | `test/claude.test.js:39`, `test/server.test.js:982` | covered |
| 7 | Anything but `true` is a kept send | `test/server.test.js:1010`, `:982` (absent) | covered |
| 8 | No field without the option or with `false` | `test/client.test.js:403` | covered |
| 9 | README shows the option and its limits | manual, `README.md:146-150` | not automatable |
| 10 | On-disk list and start line say what differs | manual, `README.md:115`, `:173` | not automatable |
| 11 | 0.5.0, protocol 1, comment, nothing removed | manual, read in the diff and the lockfile | not automatable |

Criterion 1: the recorded run was made by the build session, not the developer, and was not repeated in this review. Its script sends the `chat` frame straight over the WebSocket; the `client.send` half is pinned by `test/client.test.js:403`. The script's control run (a kept send leaves one `.jsonl`) proves its detector can see a file.
Criterion 2: the only test of an ephemeral turn asserts `ok` and the text. Steps, tools and cancel are proved for kept sends only; `ephemeral` is read at four places in `src/` (lines 245, 257, 270, 519 of `server.js`) and none is on those paths, so a second set of tests would repeat the first.
Criteria 9 to 11 were read and hold: all four clauses of 9 are in `README.md:150`; `package.json` and both version lines of `package-lock.json` say 0.5.0; `PROTOCOL_VERSION` is 1; `client/protocol.js` changed one comment line into a superset of itself.

## Read outside the diff
- `src/server.js:131-147` — the session id has two writers, `resetSession` and the `session` case at 270; an ephemeral turn reaches neither.
- `src/server.js:245`, `:253`, `:519` — `startTurn` and `buildClaudeArgs` have one call site each; no caller was left on the old signature.
- `src/server.js:487-520` — an ephemeral `chat` passes the same pairing check and busy refusal as any send; 0.4.0's `onChat` validates only `id` and `text`, so it ignores the field.
- `test/fixtures/fake-claude.js:38`, `:79`, `:146` — the fake emits a session id on every run, ephemeral included, so `test/server.test.js:1001` does exercise the guard at 270.
- `client/protocol.js:25` — `PROTOCOL_VERSION = 1`; `test/fixtures/client-0.1/` is not in the diff.
- `package-lock.json` (left out of the diff file) — two version lines changed, nothing else.
- `src/server.js:245-345` — no log call per turn; settles the "unrecorded turns" finding.
- Commit metadata of the three commits — Conventional Commits, empty bodies, no attribution lines, not pushed; author address is the finding below.
- `claude --help`, Claude Code 2.1.312 on this computer — `--no-session-persistence` exists.
- The five new tests, run by name — 5 pass. The whole suite was not run.

Unverified: `smoke.md`'s Result (a real send; needs the developer's usage) and its "200 pass"; that Tuin 0.1 to 0.3 ignore the field (only 0.4.0's handler was read). Run `npm test` once before the push.

## Findings, by file

### Commits `5605f2d`, `fbb86a4`, `88085c6`

**LOW · commit metadata · author address**
- What: all three commits are authored and committed with a personal address, not the GitHub noreply one. The repo has no `user.email` of its own, so git falls back to the global setting.
- Why: `CLAUDE.md` asks for the noreply address; main already drifts the same way (8 of its last 15 commits), so nothing new is exposed, but a push makes these three permanent.
- Rule: `CLAUDE.md` §Rules, commits · a test would have caught it: no, a convention; a commit hook would.
- Fix: set `user.email` in this repo's git config to the noreply address, then re-author the three commits before the first push.

### `src/server.js`

**LOW · line 519 · unrecorded turns, deliberate**
- What: a paired page can now run turns that leave no transcript, and Tuin prints nothing per turn, so an ephemeral turn leaves no trace on the user's computer of what the page asked their Claude account.
- Why: the transcript was the only record a user could read afterwards; the page, not the user, now decides whether it exists.
- Rule: `security.md` §8 (a switch that removes a record is flagged even when deliberate) and `security-llm.md` §5 · a test would have caught it: no, a product decision. The reason is recorded in the intent.
- Fix: none in this pull request. For the owner to decide later: one line in Tuin's terminal per ephemeral turn, naming the project.

### `README.md`

**LOW · line 150 · the option's one hard limit is not said**
- What: the README does not say that an ephemeral send needs a Claude Code that knows `--no-session-persistence`. On an older one the turn fails (the page gets the agent's last stderr line), while kept sends still work.
- Why: a page that makes every send ephemeral, as line 150 suggests, stops working entirely for such a user. This is the intent's open question 1, still undecided.
- Rule: intent, story 3 and open question 1 · a test would have caught it: no; the fake agent accepts the flag.
- Fix: once the owner decides, one sentence naming the oldest Claude Code that has the flag.

**LOW · line 166 · "This version" no longer says which**
- What: the Protocol paragraph still opens "This version adds `hello.end`…", and now ends "0.5.0 adds the optional `ephemeral`…". In a 0.5.0 README the first sentence reads as 0.5.0.
- Why: a developer cannot tell which Tuin they need for `hello.end`.
- Rule: quality, a comment that no longer matches · a test would have caught it: no.
- Fix: replace "This version" with the version that added those things.

### `test/server.test.js`

**LOW · line 1010 · half of "kept" asserted**
- What: "only ephemeral: true makes a send ephemeral" checks that the flag is absent for `false`, `'true'`, `1` and `null`, not that those sends keep their session.
- Why: criterion 7 says such a send is a kept send, and being kept has two halves: the flag and the stored session id. Both hang on one boolean today, so the gap is small.
- Rule: quality, tests assert behaviour · a test would have caught it: this is the test.
- Fix: collect each `done` text in the loop and assert that the second to fourth start with `resumed:`.

## Top 3 priority fixes
1. Commits `5605f2d`, `fbb86a4`, `88085c6` — re-author with the noreply address before the first push; it cannot be undone after.
2. `README.md:166` — name the version in place of "This version".
3. `test/server.test.js:1010` — assert the three later sends resume.

## Done well
- The page's input reaches Claude Code's argv only as `frame.ephemeral === true` choosing a fixed literal flag (`src/server.js:519`, `src/agents/claude.js:32`): no page value is on the command line, and absent is told apart from falsy on the server.
- The change is as small as the plan said: four lines in the server, three in the agent, three in the client, no new state and no new message type. The protocol file only gained.
- The server tests prove the behaviour through the agent's real command line (the fake's argv log) and the resumed session id, not through mocks, and the manual check carries its own control run.

## Built but not asked for
- Nothing in the code.
- `README.md:166`: the Protocol sentence on 0.5.0. No criterion names that section; it is accurate and in the plan.
- `docs/ephemeral-sends/smoke.md`: a build report table (model, time, tokens). Main's `docs/harden-pairing/smoke.md` has one too, so it follows the repo's habit.

## Blind spots
- Criterion 1 rests on one recorded run against Claude Code 2.1.312. No automated test can see a Claude Code release start saving again under this flag; only repeating `smoke.md` step 1 after an update would.
- The manual check looks only in folders named after its own temporary home. A snapshot of the whole of `~/.claude/projects/` before and after would match the criterion's wording exactly.
- An ephemeral send against Tuin 0.4.0 or older saves the file without a word, by decision. Only a test against an old server build would show a page author that.
- The author address of a commit is checked by nothing; a `pre-commit` or `commit-msg` hook would.

---
Stack: plain JavaScript, ES modules, Node >= 18, `ws`, `node:test`; a browser client with no DOM code in this diff; Markdown docs. Passes applied shallowly: none. `security-web.md` was read; the browser hunk only builds a JSON frame, so none of its sections had anything to judge.

## What was done with the findings
16 Dec 2026, on the developer's instruction "fix all valid".

**Fixed**
- Commits · author address: the branch is squashed into one commit authored with the GitHub noreply address before its first push. The repo's own git config still has no `user.email`; that is left for the owner to set.
- `README.md` · the option's one hard limit: the ephemeral paragraph now says it needs a Claude Code that has `--no-session-persistence` (2.1.312 has it) and that on an older one the send fails with `agent-failed` while other sends still work. No oldest version is named: it is not known.
- `README.md` · "This version": now "0.2.0 added" (the sentence first appears at tag v0.2.0).
- `test/server.test.js` · half of "kept" asserted: the test now also asserts that the second to fourth sends resume.

**Left, and why**
- `src/server.js` · unrecorded turns, deliberate: not a defect in this change; the finding asks for no fix here. For the owner to decide later: one terminal line per ephemeral turn.
