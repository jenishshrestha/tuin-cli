**Smoke test — page instructions** · this computer, your own Claude Code · no URL (Tuin is started inside the script)

**Before you start**
- From the repo root, on `feat/page-instructions`, after `npm ci`.
- Save the script from [plan/README.md](plan/README.md), "Manual check", as `/tmp/tuin-smoke-instructions.mjs`. A run makes two real ephemeral sends (no conversation file is left) and uses a little of your usage.

**1 · A real answer follows the page's instructions** — AC 6, 7, 12
```
Go to   a terminal in the repo root
Do      node --input-type=module < /tmp/tuin-smoke-instructions.mjs
See     ready, instructions taken: true · both answers end with PINEAPPLE · a usage line with four numbers after each
```

**2 · The demo pages still work under the new name** — AC 15, 18
```
Go to   npm run demo, with Tuin started in another terminal; http://localhost:5181/demo/notes.html
Do      pair the page · ask a question that needs its tool
See     the answer streams and uses the page's notes, as before
```

**3 · The README says so** — AC 16, 17, 18
```
Go to   README.md: "Add it to your web app", "Security model", "Protocol", "Troubleshooting"
Do      read the example and the three new paragraphs
See     createTuinClient with instructions · instructionsAccepted with the fallback · the 16,000 limit · result.usage · "Tuin" where it said "the bridge"
```

**No need to click** — AC 1, 2, 3, 4, 5, 8, 9, 10, 11, 13, 14 (`test/claude.test.js`, `test/server.test.js`, `test/client.test.js`, `test/package.test.js`) · under test, `npm test`: 210 pass.

**Needs a decision** — from Jenish
1. Short instructions get no cache saving (see "What the real sends showed"): the system prompt must be long enough to be cached, somewhere between 250 and 670 tokens on the model tested. The README says so. Leave it at that, or also have the client warn a developer whose instructions are too short to be cached?
2. Is 16,000 characters enough for the pages that will use this? It is one constant (`INSTRUCTIONS_MAX`).

**Worth a glance** — a kept conversation on a real page still continues from one send to the next · `createBridgeClient` in an existing page still works.

**What the real sends showed** — Claude Code 2.1.348, model claude-opus-5-5, 16 Dec 2026, ephemeral sends in a clean environment (`env -i` with `HOME`, `PATH` and `USER`), as in a normal terminal
| Instructions | Messages | First send | Every later send |
| --- | --- | --- | --- |
| one line (system prompt about 250 tokens) | the same each time | `cacheWrite` 790 | `cacheRead` 790, `cacheWrite` 0 |
| one line (about 250 tokens) | different each time | `cacheWrite` 797 | `cacheRead` 0, `cacheWrite` 797 |
| about 1,000 characters (about 670 tokens) | different each time | `cacheWrite` 1,216 | `cacheRead` 671, `cacheWrite` 545 |
| about 2,200 characters (about 1,150 tokens) | different each time | already cached by an earlier run | `cacheRead` 1,151, `cacheWrite` 545 |

- The system prompt is cached on its own once it is long enough: about 250 tokens was never read back, about 670 was. Below the minimum, a send is read from cache only when the whole request repeats, message included.
- Above it, the system prompt is read from cache by every later send: a new conversation, an ephemeral send, and a later run of Tuin.
- The 545 tokens written on every send with a new message are the message and what Claude Code attaches to it, not the page's instructions.
- First measured inside the build session, the same sends wrote about 630 more tokens each time and never read a repeated request back: that session's own environment text differed on every send. Those numbers are left out here; the developer's own run (below) and the clean-environment runs agree with each other.

**Build report** — each dispatch as its usage report gave it
| Task | Model | Time | Tokens | Commits |
| --- | --- | --- | --- | --- |
| 1 · Page instructions | sonnet | 2m 50s | 119,092 | `3df6d9f` |
| Review · the branch | fable | 5m 53s | 121,284 | review.md |
| Fix · review findings | sonnet | 1m 21s | 40,342 | `6f5f256` |
| **Total** | | 10m 04s | 280,718 | 2 |

Tokens are the subagents' own; this session's context is not in them.

The README's caching sentence was corrected in this session, with no dispatch (`be87795`). The hashes are the build's own commits, kept on the local branch `backup/feat/page-instructions`; the pushed branch is one squashed commit.

**Changed by the review fixes** — one thing a page developer can see: the client now throws when it is created with instructions that hold a NUL character (before, the page stayed at "connecting" with no error). Covered by `test/client.test.js`; nothing to click. The rest is README wording (step 3 reads it) and tests. `npm test` after the fixes: 211 pass.

## Result
16 Dec 2026, this computer, Claude Code 2.1.348.

Step 1 was run by the developer in their own terminal, before the review fixes, and passed. Their output:

```
ready, instructions taken: true
c1 answer: Hi!

PINEAPPLE
c1 usage: {"input":2,"cacheRead":0,"cacheWrite":819,"output":15}
c2 answer: Hi!

PINEAPPLE
c2 usage: {"input":2,"cacheRead":819,"cacheWrite":0,"output":15}
```

Steps 2 and 3 were not done by the developer; `npm test` and the diff cover what they show, except the demo pages in a real browser. The sessions the probes left under `~/.claude/projects/` were deleted.
