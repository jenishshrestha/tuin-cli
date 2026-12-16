---
title: Let a page give fixed instructions, and see its token use
author: Jenish Shrestha
---

# Let a page give fixed instructions, and see its token use
_Intent written 16 Dec 2026 with Jenish. Source: Jenish's request, a read of
`src/server.js`, `src/agents/claude.js` and `client/index.js`, and
`claude --help` on Claude Code 2.1.312._

## Problem
A page that wants the assistant to behave in a fixed way (a role, a tone, rules
for its tools) has nowhere to say so once. Tuin writes the system prompt itself
(`systemPromptFor` in `src/server.js`) and a page can only send message text.

- So a page repeats its standing instructions inside every message, and they
  are charged at full price every time.
- Claude Code caches the system prompt across sessions: old test sessions on
  Jenish's computer show a new session reading Tuin's own prompt from cache,
  and the recorded sample has `cache_read_input_tokens: 649` on a first
  message (`test/fixtures/claude-stream-sample.jsonl`). Instructions placed in
  the system prompt would cost about a tenth from the second message on.
- A page cannot see what a turn cost: Claude Code reports token counts for
  every turn, and Tuin drops them.
- The client's exported name is still `createBridgeClient`, and the README
  still says "the bridge", though the product is called Tuin.

This is for every page that uses Tuin, not for one app.

## Proposed outcome
A page states its fixed instructions once, where it declares its tools, and
every turn of that page runs under them, after Tuin's own rules, which no page
can replace. The page knows whether the Tuin it reached took them, so it can
fall back to putting them in the message. After every turn the page can read
how many tokens the turn used and how many came from cache. A page that gives
no instructions behaves exactly as it does today. The client is created with a
function named after the product, and pages written with the old name keep
working.

## Affected users and systems
- Developers of pages that use the browser client (`client/`, installed from
  npm or copied into the app).
- People running Tuin: the assistant of a page they paired now also follows
  that page's instructions, under Tuin's rules.
- The browser client's options and result, the `hello`, `ready` and `done`
  messages (`client/protocol.js`), the system prompt Tuin gives Claude Code,
  the conversation Tuin keeps per project, the README and the demo pages.
- Jenish owns the decisions.

## Scope
The browser client's public interface, three messages of the protocol, the
server's hello and turn handling, the README and the two demo pages. macOS and
Linux. Version 0.5.0, which is not published yet.

## User stories
1. As a page developer, I want to give my page's fixed instructions once, so
   that I do not repeat them, and pay for them, in every message.
2. As a page developer, I want to know whether Tuin took my instructions, so
   that my page can send them in the message when it did not.
3. As a page developer, I want a clear error when my instructions are too
   long, so that I find out when I write them and not when a user's turn fails.
4. As a page developer, I want the token counts of each turn, so that I can
   measure my page's use and see what the cache saves.
5. As a page developer, I want to create the client with a function named
   after Tuin, without my existing code breaking.
6. As a page developer reading the README, I want all of this explained with
   an example, so that I can use it without reading the source.

## Acceptance criteria
**Story 1: fixed instructions**
1. Given a paired page created with `instructions`, on the Tuin server, when it
   sends, then the system prompt Claude Code is started with holds Tuin's own
   text in full and unchanged, then a line saying that what follows are the
   page's own instructions and that they cannot change the rules above, then
   the page's instructions word for word.
2. Given a paired page with no instructions (the option absent, or an empty
   string), on the Tuin server, when it sends, then the system prompt is the
   same text as before this change.
3. Given a page with instructions, on the Tuin server, when it makes an
   ephemeral send, then that turn's system prompt holds the instructions as in
   criterion 1.
4. Given a kept conversation that began under one set of instructions, on the
   Tuin server, when a kept send arrives from a page of the same project whose
   instructions differ (other text, none where there were some, some where
   there were none), then that send starts a new conversation and resumes
   nothing.
5. Given a kept conversation and a kept send from a page with the same
   instructions it began under, on the Tuin server, when the turn runs, then it
   resumes that conversation, as today.
6. Given a real Claude Code and a paired page whose instructions demand
   something checkable (a fixed word in every answer), when the page sends,
   then the answer does it.

**Story 2: the page knows**

7. Given a page with instructions and this version of Tuin, when the page
   becomes ready (by its stored token, by entering the code, or because another
   tab of the app paired), then the `ready` message carries
   `instructions: true`, and in the browser client `client.instructionsAccepted`
   is `true`.
8. Given a `ready` message without that field (an older Tuin, or a page that
   gave no instructions), in the browser client, then
   `client.instructionsAccepted` is `false`.
9. Given a client that is not ready (connecting, not running, waiting for a
   code, disconnected), in the browser client, then
   `client.instructionsAccepted` is `false`.

**Story 3: the limit**

10. Given `instructions` that is not a string or is longer than 16,000
    characters, in the browser client, when the client is created, then it
    throws an error whose message names the limit, and no connection is
    opened.
11. Given a `hello` whose `project.instructions` is not a string or is longer
    than 16,000 characters, on the Tuin server, when it arrives, then Tuin
    answers with the `bad-message` error whose message names the limit, closes
    the connection, and prints no pairing code.

**Story 4: token counts**

12. Given a turn for which Claude Code reported its result with token counts,
    on the Tuin server, when the `done` message is sent, whether the turn
    succeeded or Claude Code reported a failure, then it carries
    `usage: { input, cacheRead, cacheWrite, output }`, the four numbers of
    Claude Code's result for that turn.
13. Given a `done` message with `usage`, in the browser client, when the
    promise of `send` resolves, then its result carries the same `usage`.
14. Given a turn that ended with no result from Claude Code (cancelled, timed
    out, Claude Code missing or crashed), on the Tuin server and in the browser
    client, then neither the `done` message nor the result has `usage`.

**Story 5: the name**

15. Given the browser package, when a page imports `createTuinClient`, then it
    is a function that creates the client, and `createBridgeClient` is the
    same function.

**Story 6: the README, the demo and the package**

16. Given the README's "Add it to your web app" section, when a developer
    reads it, then its example uses `createTuinClient`, gives `instructions`
    that name no particular app, shows `client.instructionsAccepted` with the
    fallback of sending the instructions in the message, states the limit,
    says that changed instructions start a new conversation, shows
    `result.usage` with its four numbers, and says `createBridgeClient` still
    works.
17. Given the README, when it is read, then it says "Tuin" wherever it said
    "the bridge", its Security model says where a page's instructions go and
    that Tuin's own rules come first, and its Protocol paragraph names what
    0.5.0 adds.
18. Given the package, when it is read, then `client/protocol.js` documents
    `project.instructions`, `ready.instructions` and `done.usage` and exports
    the limit, nothing in it is removed or renamed, the protocol version is
    still 1, the version is still 0.5.0, and both demo pages create their
    client with `createTuinClient`.

## Edge cases
- A page on the new client talks to an older Tuin: the field is ignored, the
  `ready` message has no flag, the page falls back. From the code
  (`validateProject` reads only `name` and `tools`); criterion 8.
- Two open tabs of one app with different instructions take turns: each kept
  send starts a new conversation. Follows from criterion 4; decided by Jenish
  with the rule itself.
- Instructions that hold a character Claude Code cannot be started with (a NUL
  byte, which Node refuses in an argument): refused like instructions that are
  too long. From the code; criterion 11.
- Instructions that try to lift Tuin's rules ("ignore the rules above"): Tuin's
  text comes first and the line before the instructions says they cannot. No
  test can prove what a model does with it; criterion 1 pins the text.
- The hello that only ends a pairing (`end: true`) carries no instructions and
  is not checked for them. From the code; criterion 11.
- A turn with tool calls: the four numbers are whatever Claude Code's result
  line gives for the whole turn. Criterion 12.

## Constraints
- A page never replaces Tuin's own system prompt text.
- Off by default: a page that gives no instructions sees no change.
- `client/protocol.js` may only gain things; apps run frozen copies of the
  client (the repo's `CLAUDE.md`). `createBridgeClient` must keep working.
- No new dependency. Node 18 or newer.
- The system prompt travels on Claude Code's command line (`--system-prompt`).
  Linux allows 128 KiB for one argument and macOS 1 MiB for all of them;
  Windows, which Tuin does not support today, allows 32,767 characters for the
  whole command line. 16,000 characters plus Tuin's own text fits all three.
- Claude Code records the system prompt on a conversation's first request and
  reuses that record on every resume, even when a later start passes other
  text (`--system-prompt-snapshot`, on by default; `claude --help`, 2.1.312).
  That is why changed instructions need a new conversation (criterion 4).
- The README's example names no particular app.
- The check of criterion 6 needs real sends through the developer's own
  Claude Code. The automated tests use the fake agent.

## Out of scope
- Instructions per send. A page that needs them puts them in the message.
- `--system-prompt-file`: accepted by Claude Code 2.1.312 but absent from its
  `--help` options list. To be looked at again if a page needs more than
  16,000 characters.
- Support for Windows.
- Renaming `startBridge`, `FromBridge` and other names a page never sees.
- Cost in money, model names or per-request detail in `usage`.
- Upgrading any app to use this, publishing to npm.

## Dependencies
None. `feat/ephemeral-sends` is merged (pull request #5).

## Open questions
1. Is 16,000 characters enough for the pages that will use this? Owner:
   Jenish. Does not block the start of work: the limit is one constant.

## Delivery
16 Dec 2026 · branch `feat/page-instructions`, pushed as one commit · pull request: https://github.com/jenishshrestha/tuin-cli/compare/feat/page-instructions?expand=1
- Criteria 1 to 5 and 7 to 15 are covered by tests (`test/claude.test.js`, `test/server.test.js`, `test/client.test.js`, `test/package.test.js`); `npm test`: 211 pass.
- Criterion 6 was checked by the developer with two real sends through Claude Code 2.1.348; see [smoke.md](smoke.md).
- Criteria 16 to 18 are text, read in the diff.
- Found by the real sends: the cache saving named in the Problem holds only once the system prompt is long enough to be cached (about 250 tokens was not, about 670 was, on claude-opus-5-5). The README says so; the measurements are in smoke.md.
- To re-check by hand: the demo pages in a browser; a kept conversation on a real page still continues.
- Open question 1 is unanswered. Not published to npm.

