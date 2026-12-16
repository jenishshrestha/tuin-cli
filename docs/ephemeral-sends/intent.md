---
title: Let a page make a send that leaves no conversation file
author: Jenish Shrestha
---

# Let a page make a send that leaves no conversation file
_Intent written 16 Dec 2026 with Jenish. Source: a look at `~/.claude/projects`
on Jenish's computer, a read of `src/agents/claude.js`, `src/server.js` and
`client/index.js`, and `claude --help` on Claude Code 2.1.312._

## Problem
Tuin starts Claude Code once for every message a page sends. Claude Code saves
each of those runs as a plaintext `.jsonl` file under `~/.claude/projects/`, in a
folder named after the project's scratch folder. The files hold the
conversation and the page's tool results.

- A page has no way to stop this. Tuin saves every send, because a saved
  session is what lets the next send continue the conversation.
- Some pages never continue a conversation: they keep their own history and
  start fresh on every send. For them every file is waste, and it is the user's
  disk and the user's data in plaintext. Evidence: one such app (OfCourse) left
  57 files, 4 MB, on Jenish's computer.
- Other pages want both: a conversation that continues, and one-off requests
  beside it that need no memory.
- The README says these transcripts stay on disk until the user deletes them
  ([README.md](../../README.md), "Unpair").

## Proposed outcome
A page decides, send by send, whether a send is kept. A send the page marks as
ephemeral leaves no conversation file on the user's computer and stands on its
own: it does not continue the page's conversation, and the conversation does
not remember it. A page that marks nothing behaves exactly as it does today.

## Affected users and systems
- People running Tuin on their own computer: fewer files under
  `~/.claude/projects/`.
- Developers of pages that use the browser client (`client/`, which an app
  installs from npm or copies into its own code).
- The browser client's `send`, the `chat` message of the protocol
  (`client/protocol.js`), the server's handling of a turn, the way Tuin starts
  Claude Code, the README and the package version.
- Jenish owns the decisions.

## Scope
The browser client's public interface, the protocol's `chat` message, the turn
Tuin runs for it, the README and the package version. macOS and Linux, with a
Claude Code that has `--no-session-persistence` (2.1.312 has it).

## User stories
1. As a page developer, I want to make a send that leaves no conversation file,
   so that my page does not fill the user's disk with transcripts it never
   reads.
2. As a developer of a page that keeps a conversation going, I want an ephemeral
   send to leave that conversation alone, so that I can use both kinds of send
   on one page.
3. As a page developer reading the README, I want to know how to ask for an
   ephemeral send and what its limits are, so that I do not assume files are
   gone when they are not.

## Acceptance criteria
**Story 1: a send that leaves no file**
1. Given a paired page and a real Claude Code on the user's computer, when the
   page calls `client.send(text, { ephemeral: true })` and the send ends, then
   no file exists under `~/.claude/projects/` that was not there before the
   send.
2. Given a paired page, in the browser client, when it makes an ephemeral send,
   then `onDelta` and `onStep` are called, the page's tools can be called, the
   send can be cancelled, and the promise resolves with `{ ok, text }` or an
   error, the same as for a send without the option.
3. Given a page whose earlier sends built a conversation, on the Tuin server,
   when the page makes an ephemeral send, then Claude Code is started without
   being asked to resume any session.

**Story 2: the kept conversation is left alone**

4. Given a page with a conversation of two or more kept sends, on the Tuin
   server, when the page makes an ephemeral send and then a send without the
   option, then that last send continues the same conversation the kept sends
   were in.
5. Given a page whose only earlier send was ephemeral, on the Tuin server, when
   it makes a send without the option, then that send starts a new conversation
   and resumes nothing.
6. Given a page that never passes the option, on the Tuin server, when it sends,
   then Claude Code is started with the same arguments as in tuin-cli 0.4.0.
7. Given a `chat` message whose `ephemeral` is anything other than `true`
   (absent, `false`, a string, a number), on the Tuin server, when the turn
   runs, then it is a kept send.
8. Given a page that calls `client.send` without the option or with
   `ephemeral: false`, in the browser client, when the `chat` message is sent,
   then it carries no `ephemeral` field.

**Story 3: the README and the package say so**

9. Given the README's "Add it to your web app" section, when a developer reads
   it, then it shows `ephemeral: true` on `send`, says that such a send leaves
   no conversation file, does not continue the conversation and is not
   remembered by it, and says that Tuin 0.4.0 or older ignores the option and
   still saves.
10. Given the README's list of what stays on disk and its line on how Claude
    Code is started, when a developer reads them, then both say what differs
    for an ephemeral send.
11. Given the package, when it is read, then `package.json` and
    `package-lock.json` say 0.5.0, the protocol version is still 1, the `chat`
    message in `client/protocol.js` documents the new optional field, and
    nothing in that file is removed or renamed.

## Edge cases
- A page on the new client talks to Tuin 0.4.0 or older: the option is ignored
  without a word and the file is saved. Decided by Jenish: documented in the
  README (criterion 9), no signal to the page.
- An ephemeral send while another send of the same project is running: refused
  as busy, as any send is today. From the code (`src/server.js`); criterion 2.
- `newConversation()` before or after an ephemeral send: works as today; an
  ephemeral send neither needs it nor is changed by it. From the code;
  criteria 4 and 5.
- A new-conversation request that arrives while an ephemeral send runs: the
  conversation is forgotten, as today, and the ephemeral send does not bring
  one back. From the code; criterion 5.
- The files already under `~/.claude/projects/` from earlier sends: decided out
  of scope by Jenish.

## Constraints
- Off by default: pages that rely on resuming must see no change.
- `client/protocol.js` may only gain things, because apps run frozen copies of
  the client (the repo's `CLAUDE.md`).
- No new dependency. Node 18 or newer.
- Claude Code's `--no-session-persistence` works only in print mode and makes
  the session impossible to resume; Tuin already runs Claude Code in print
  mode.
- The check of criterion 1 needs one real send through the developer's own
  Claude Code. The automated tests use the fake agent and never touch
  `~/.claude`.

## Out of scope
- A client-wide default that makes every send of a page ephemeral. It can be
  added later if a page needs the guarantee.
- Telling the page that an older Tuin ignored the option.
- Deleting the conversation files that already exist.
- Tuin's own files for a project (`~/.tuin/scratch/<id>/`,
  `~/.tuin/mcp/<id>.json`).
- Upgrading OfCourse from tuin-cli 0.1.0: a later, separate step.
- Committing, pushing and publishing to npm: only on Jenish's word.

## Dependencies
None.

## Open questions
1. What should an ephemeral send do when the installed Claude Code is too old
   to know `--no-session-persistence`? Today it would end as a failed turn.
   Owner: Jenish. Does not block the start of work.

## Delivery
16 Dec 2026 · branch `feat/ephemeral-sends`, pushed as one commit · pull request: https://github.com/jenishshrestha/tuin-cli/compare/feat/ephemeral-sends?expand=1
- Criteria 2 to 8 are covered by tests (`test/claude.test.js`, `test/server.test.js`, `test/client.test.js`); `npm test`: 200 pass.
- Criterion 1 was checked by hand with one real send through Claude Code 2.1.312 and a control; see [smoke.md](smoke.md).
- Criteria 9 to 11 are text and a version, read in the diff.
- To re-check by hand: smoke.md step 1 after a Claude Code update; a kept conversation on a real page still continues.
- Open question 1 is not built. Not published to npm.

