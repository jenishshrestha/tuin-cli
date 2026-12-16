# Ephemeral sends Implementation Plan

**Intent:** ../intent.md (11 criteria; open question 1 does not block and is not built)
**Goal:** `client.send(text, { ephemeral: true })` runs a turn that leaves no conversation file, resumes nothing and is not resumed, while every other send behaves as in 0.4.0.
**Approach:** The option travels as one optional field, `ephemeral: true`, on the existing `chat` message. For such a turn the server passes it to `buildClaudeArgs`, which adds `--no-session-persistence` in place of `--resume`, and the server does not keep that turn's session id, so the project's kept conversation is untouched. No new state, no new message type, protocol version stays 1.
**Test layers:** Unit and integration, both on Node's built-in runner, run together with `npm test` (`node --test test/*.test.js`). Unit tests pin the two decisions that live in one module: which arguments `buildClaudeArgs` gives (criteria 3 and 6, `test/claude.test.js`) and when the client puts the field on the `chat` message (criterion 8, `test/client.test.js`, against its stub bridge). Integration tests start the real server on port 0 with a temporary home and the fake `claude` (`test/server.test.js`) and prove what crosses the WebSocket and the agent's command line: criteria 2, 3, 4, 5 and 7. Criterion 1 needs a real Claude Code and the user's own `~/.claude`, which the tests never touch: it is the manual check below. Criteria 9 to 11 are text and a version number, read in the diff.
**Constraints:**
- ES modules, plain JavaScript, Node >= 18, one runtime dependency (`ws`). Ask before adding any dependency.
- `client/`: the browser package. No Node imports. `client/protocol.js` is the shared contract for both sides: never remove or rename anything in it, because apps run frozen copies of the client; it may only gain things.
- Tests use `node:test` and `node:assert/strict`. Integration tests start the bridge on port 0 with a temporary `TUIN_HOME`; never use `~/.tuin` or a fixed port.
- Security: the bridge listens on 127.0.0.1 only. Never give the agent file or shell tools: it calls only the page's own tools.
- Commits follow Conventional Commits. No `Co-Authored-By` or other AI attribution lines in commits or pull requests. Never push.
- For this work: no commit, no push and no `npm publish` until Jenish says so. The task's commit message is the one to use then.
- Run a test file with a time limit while a test in it can still fail: a failing test that leaves a stub server open keeps `node --test` running for ever. `node --test --test-timeout=20000 test/<file>.test.js`.

**Standards:** none beyond the repo's `CLAUDE.md`.

## Verified facts
- Claude Code 2.1.312, `claude --help`: `--no-session-persistence  Disable session persistence - sessions will not be saved to disk and cannot be resumed (only works with --print)`. Tuin already starts it with `-p` (`src/agents/claude.js:19`).
- Run on 16 Dec 2026 in an empty folder: `claude -p --no-session-persistence --tools ''` answered and left no `.jsonl`. Claude Code still made the project's folder under `~/.claude/projects/` with an empty `memory` folder in it, once per working folder; no file.
- The same day, a kept send through Tuin 0.4.0 left one `.jsonl` in `~/.claude/projects/<…>-scratch-<id>/`, seen by the manual check's script below.
- The server reads only `id` and `text` from a `chat` message (`src/server.js:485-489`); any other field is ignored, so Tuin 0.4.0 or older ignores `ephemeral`.

## Files
| Path | Create or modify | Responsibility |
| --- | --- | --- |
| `src/agents/claude.js` | modify | `buildClaudeArgs` takes `ephemeral` |
| `src/server.js` | modify | a `chat` message's `ephemeral` reaches the turn; the turn's session id is not kept |
| `client/index.js` | modify | `send` takes `ephemeral` and puts it on the `chat` message |
| `client/protocol.js` | modify | the comment that documents the `chat` message |
| `test/fixtures/fake-claude.js` | modify | the fake agent accepts the new flag |
| `test/claude.test.js`, `test/server.test.js`, `test/client.test.js` | modify | the tests below |
| `README.md` | modify | the option, the on-disk list, the Protocol line, the line on how Claude Code is started |
| `package.json`, `package-lock.json` | modify | version 0.5.0 |

## Tasks
| # | Task | Wave | Consumes | Kind |
| --- | --- | --- | --- | --- |
| 1 | [Ephemeral sends](task-1-ephemeral-sends.md) | 1 | — | transcription |

One task: the whole change is about fifteen lines of source across four files that only make sense together, with their tests, the README and the version.

## Manual check (criterion 1)
After the task, from the repo root. It starts Tuin inside the script on a free port with a temporary home, pairs a page by itself, makes one real send through your own Claude Code and lists the files Claude Code saved for it. It uses a little of your usage.

```sh
cat > /tmp/tuin-smoke.mjs <<'EOF'
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { WebSocket } from 'ws';
import { startBridge } from './src/server.js';

const projects = path.join(os.homedir(), '.claude', 'projects');
const home = fs.mkdtempSync(path.join(os.tmpdir(), 'tuin-smoke-'));
const bridge = await startBridge({ port: 0, home, log: () => {} });
const ws = new WebSocket(`ws://127.0.0.1:${bridge.port}/ws`, { origin: 'http://localhost:5181' });
const send = (o) => ws.send(JSON.stringify(o));
ws.on('open', () => send({ t: 'hello', v: 1, project: { name: 'Smoke', tools: [] } }));
ws.on('message', async (data) => {
  const f = JSON.parse(String(data));
  if (f.t === 'pair-required') send({ t: 'pair', code: bridge.pendingRequests()[0].code });
  if (f.t === 'ready') send({ t: 'chat', id: 'c1', text: 'Say hi in one word.', ephemeral: !process.env.KEPT });
  if (f.t !== 'done') return;
  console.log(f.ok ? `answer: ${f.text}` : `failed: ${JSON.stringify(f.error)}`);
  await bridge.close();
  // Claude Code names a project folder after the working folder, which is inside this run's home.
  const saved = fs.readdirSync(projects, { recursive: true })
    .filter((x) => x.includes(path.basename(home)) && fs.statSync(path.join(projects, x)).isFile());
  console.log(saved.length ? `saved under ~/.claude/projects:\n${saved.join('\n')}` : 'no file saved under ~/.claude/projects');
  process.exit(0);
});
EOF
node --input-type=module < /tmp/tuin-smoke.mjs          # ephemeral
KEPT=1 node --input-type=module < /tmp/tuin-smoke.mjs   # control: a kept send
```

Expected: the first run prints an answer and `no file saved under ~/.claude/projects`; the control prints an answer and one `.jsonl` path. The control leaves that one file behind; delete it if you like.

## Criteria coverage
| Criterion | Task | Test that proves it |
| --- | --- | --- |
| 1 | 1 | Not automatable: needs a real Claude Code and the user's `~/.claude`. The manual check above. |
| 2 | 1 | `test/server.test.js` "an ephemeral chat saves no session…": the ephemeral send ends `ok` with its text. Tools, steps and cancel run the code they ran before, proved by the existing "tool turn sends step start and end…" and "cancel stops the agent…". |
| 3 | 1 | `test/claude.test.js` "ephemeral asks Claude Code to save no session, and never resumes"; `test/server.test.js` "an ephemeral chat saves no session…" (the answer carries no `resumed:`) |
| 4 | 1 | `test/server.test.js` "an ephemeral chat saves no session…": the send after it resumes the same session id as before |
| 5 | 1 | `test/server.test.js` "a send after an ephemeral one resumes nothing" |
| 6 | 1 | `test/claude.test.js`: the same test asserts the flag is absent without the option; the existing "no built-in tools, restricted, strict MCP, dontAsk" and "resume id is passed…" pin the rest |
| 7 | 1 | `test/server.test.js` "only ephemeral: true makes a send ephemeral" |
| 8 | 1 | `test/client.test.js` "send puts ephemeral on the chat message only when asked" |
| 9 | 1 | Not automatable: README text, read in the diff |
| 10 | 1 | Not automatable: README text, read in the diff |
| 11 | 1 | Not automatable: version and comment, read in the diff; `test/package.test.js` still passes, so `PROTOCOL_VERSION` and the exports are intact |
