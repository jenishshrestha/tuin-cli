**Smoke test — ephemeral sends** · this computer, your own Claude Code · no URL (Tuin is started inside the script)

**Before you start**
- From the repo root, on `feat/ephemeral-sends`, after `npm ci`.
- Save the script from [plan/README.md](plan/README.md), "Manual check", as `/tmp/tuin-smoke.mjs`. Each run makes one real send and uses a little of your usage.

**1 · An ephemeral send leaves no file** — AC 1
```
Go to   a terminal in the repo root
Do      node --input-type=module < /tmp/tuin-smoke.mjs
See     answer: <a word> · no file saved under ~/.claude/projects
```

**2 · A kept send still leaves one (control)** — AC 6
```
Go to   the same terminal
Do      KEPT=1 node --input-type=module < /tmp/tuin-smoke.mjs
See     answer: <a word> · saved under ~/.claude/projects: one .jsonl path
Other   delete that folder afterwards if you like; it is the control's only trace
```

**3 · The README says so** — AC 9, 10, 11
```
Go to   README.md: "Unpair", "Add it to your web app", "Protocol", "Security model"; package.json
Do      read the four places and the version
See     ephemeral: true on send, what it does, that Tuin 0.4.0 or older ignores it; version 0.5.0
```

**No need to click** — AC 2, 3, 4, 5, 7, 8 (`test/claude.test.js`, `test/server.test.js`, `test/client.test.js`) · under test, `npm test`: 200 pass.

**Needs a decision** — from Jenish
1. An ephemeral send on a Claude Code too old to know `--no-session-persistence` ends as a failed turn today. Leave it so, or have Tuin say what to update?

**Worth a glance** — a kept conversation on a real page (`npm run demo`) still continues from one send to the next.

**Build report** — each dispatch as its usage report gave it
| Task | Model | Time | Tokens | Commits |
| --- | --- | --- | --- | --- |
| 1 · Ephemeral sends | haiku | 2m 02s | 66,913 | `fbb86a4` |
| Review · the branch | fable | 4m 01s | 90,406 | review.md |
| Fix · review findings | sonnet | 0m 25s | 24,832 | `c60703c` |
| **Total** | | 6m 28s | 182,151 | 2 |

Tokens are the subagents' own; this session's context is not in them.

## Result
16 Dec 2026, this computer, Claude Code 2.1.312. Not run by the developer: one-shot run. Steps 1 and 2 were run by Claude in the session, with this output:

```
== ephemeral
answer: Hi!
no file saved under ~/.claude/projects
== control (kept)
answer: Hi!
saved under ~/.claude/projects:
-private-var-folders-…-tuin-smoke-2mRlux-scratch-fd75ca05f1e7/69069f29-1245-41d7-946a-14460ad8110a.jsonl
```

The control's folder was deleted afterwards. Step 3 was not read by the developer; the text is in the branch's diff.

**Changed by the review fixes** — nothing to click again. The fixes are two README sentences (step 3 reads them) and one stronger test assertion; `npm test`: 200 pass after them.

The hashes above are the build's own commits, kept on the local branch `backup/feat/ephemeral-sends`; the pushed branch is one squashed commit.
