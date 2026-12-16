# Page instructions Implementation Plan

**Intent:** ../intent.md (18 criteria; open question 1 does not block: the limit is one constant)
**Goal:** A page gives fixed instructions once and Tuin puts them in the system prompt after its own rules; the page learns whether they were taken; each turn's token counts reach the page; the client is created with `createTuinClient`.
**Approach:** Three optional additions to existing messages, no new message type and no new state on the wire: `instructions` inside `hello.project`, `instructions: true` on `ready`, `usage` on `done`. The server keeps the text on the tab, appends it in `systemPromptFor`, and remembers which system prompt a kept conversation began with, so a kept send under another prompt starts a new conversation (Claude Code would otherwise go on with the recorded one). The client validates the option when it is created, sets one flag from `ready`, and copies `usage` from `done` to the result. `createTuinClient` becomes the function's name and `createBridgeClient` an alias of it.
**Test layers:** Unit and integration, both on Node's built-in runner, run together with `npm test` (`node --test test/*.test.js`). Unit tests pin the decisions that live in one module: how a result line's token counts are mapped (`test/claude.test.js`, criterion 12), and in the client the validation, the hello it sends, the flag it reads from `ready` and the `usage` it copies (`test/client.test.js` against its stub bridge, criteria 7 to 10 and 13 to 15). Integration tests start the real server on port 0 with a temporary home and the fake `claude` (`test/server.test.js`) and prove what crosses the WebSocket and the agent's command line: criteria 1 to 5, 7, 8, 11, 12 and 14. The refusal has its test: a hello with instructions that are too long, not text, or hold a NUL is turned away and no pairing code is made (criterion 11). Criterion 6 needs a real Claude Code: the manual check below. Criteria 16 to 18 are text, read in the diff.
**Constraints:**
- ES modules, plain JavaScript, Node >= 18, one runtime dependency (`ws`). Ask before adding any dependency.
- `client/`: the browser package. No Node imports. `client/protocol.js` is the shared contract for both sides: never remove or rename anything in it, because apps run frozen copies of the client; it may only gain things.
- Tests use `node:test` and `node:assert/strict`. Integration tests start the bridge on port 0 with a temporary `TUIN_HOME`; never use `~/.tuin` or a fixed port.
- Security: the bridge listens on 127.0.0.1 only. Never give the agent file or shell tools: it calls only the page's own tools.
- Commits follow Conventional Commits. No `Co-Authored-By` or other AI attribution lines in commits or pull requests. Never push.
- For this work: no push and no `npm publish` until Jenish says so. The version stays 0.5.0.
- A page never replaces Tuin's own system prompt text: the five lines `systemPromptFor` returns today stay first, unchanged.
- Run a test file with a time limit while a test in it can still fail: a failing test that leaves a stub server open keeps `node --test` running for ever. `node --test --test-timeout=20000 test/<file>.test.js`.

**Standards:** the plugin's `references/security.md` §2 (untrusted input: the page's text is checked before anything is done with it) and `references/security-llm.md` (a page's text in the system prompt: Tuin's rules first, the page's text labelled as the page's).

## Verified facts
- `claude --help`, Claude Code 2.1.312: `--system-prompt-snapshot <on|off>`, on by default: "the prompt is rendered on the conversation's first request — a --system-prompt or --append-system-prompt included — sent, and recorded; every later request and resume sends the record as-is, even when a later launch passes different text". So a resumed conversation keeps the instructions it began with.
- Claude Code's result line carries `usage` with `input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens` and `output_tokens` (the recorded sample, `test/fixtures/claude-stream-sample.jsonl`: 2, 3808, 649, 89).
- `validateProject` (`src/server.js:60-77`) reads only `name` and `tools` from `hello.project`, so Tuin 0.4.0 and the merged 0.5.0 work ignore `project.instructions`.
- Node refuses to start a program with an argument that holds a NUL character (`child_process.spawn` throws), so such instructions must be refused at the hello.
- The client handles an `error` message only for `unsupported-version` and for a pairing in progress (`client/index.js:233-244`): a hello refused as `bad-message` is not shown to the page. That is why the client itself throws when it is created (criterion 10).
- `test/claude.test.js` "result line gives session and result events" compares the whole result event of a line without `usage`: the event must gain `usage` only when the line has one.

## Shared contract
Defined once, in `client/protocol.js`, used by the client and the server:

```js
export const INSTRUCTIONS_MAX = 16000; // characters (String length)
```

The comment block at the top of that file gains, on the existing lines:

```js
//   hello  { t, v, project: { name, tools: [{ name, description, inputSchema }], instructions? }, token?, end? }
//     instructions: the page's fixed instructions, at most INSTRUCTIONS_MAX characters. Tuin adds
//     them to the system prompt after its own rules. An older Tuin ignores them: see ready.
//   ready   { t, projectId, agent, instructions? }
//     instructions: true when Tuin took the page's instructions.
//   done    { t, id, ok, text?, error?: { code, message, hint? }, usage?: { input, cacheRead, cacheWrite, output } }
//     usage: Claude Code's token counts for the turn, when it reported them.
```

## Files
| Path | Create or modify | Responsibility |
| --- | --- | --- |
| `client/protocol.js` | modify | `INSTRUCTIONS_MAX`; the comments above |
| `client/index.js` | modify | `createTuinClient` and its alias; the `instructions` option; `instructionsAccepted`; `usage` on the result |
| `src/server.js` | modify | the hello check; the text on the tab; `ready`; `systemPromptFor`; a new conversation when the prompt differs; `usage` on `done` |
| `src/agents/claude.js` | modify | `parseClaudeLine` maps a result line's token counts |
| `test/fixtures/fake-claude.js` | modify | the fake's result lines carry token counts |
| `test/helpers.js` | modify | `connectPage` can send `instructions` |
| `test/claude.test.js`, `test/server.test.js`, `test/client.test.js`, `test/package.test.js` | modify | the tests |
| `README.md` | modify | the example, instructions, token counts, "Tuin" for "the bridge", Security model, Protocol |
| `demo/notes.html`, `demo/tasks.html` | modify | `createTuinClient` |

## Tasks
| # | Task | Wave | Consumes | Kind |
| --- | --- | --- | --- | --- |
| 1 | [Page instructions, token counts and the client's name](task-1-page-instructions.md) | 1 | — | judgement |

One task: the client and the server change the same three messages, and neither half can be tested apart from the contract they share.

## Manual check (criterion 6)
After the task, from the repo root. It starts Tuin inside the script on a free port with a temporary home, pairs a page that gives instructions, and makes two real ephemeral sends through your own Claude Code (they leave no conversation file). It uses a little of your usage.

```sh
cat > /tmp/tuin-smoke-instructions.mjs <<'EOF'
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { WebSocket } from 'ws';
import { startBridge } from './src/server.js';

const home = fs.mkdtempSync(path.join(os.tmpdir(), 'tuin-smoke-'));
const bridge = await startBridge({ port: 0, home, log: () => {} });
const ws = new WebSocket(`ws://127.0.0.1:${bridge.port}/ws`, { origin: 'http://localhost:5181' });
const send = (o) => ws.send(JSON.stringify(o));
const instructions = 'End every answer with the word PINEAPPLE.';
const ask = (id) => send({ t: 'chat', id, text: 'Say hi in one word.', ephemeral: true });
ws.on('open', () => send({ t: 'hello', v: 1, project: { name: 'Smoke', tools: [], instructions } }));
ws.on('message', async (data) => {
  const f = JSON.parse(String(data));
  if (f.t === 'pair-required') send({ t: 'pair', code: bridge.pendingRequests()[0].code });
  if (f.t === 'ready') {
    console.log(`ready, instructions taken: ${f.instructions === true}`);
    ask('c1');
  }
  if (f.t !== 'done') return;
  console.log(f.ok ? `${f.id} answer: ${f.text}` : `${f.id} failed: ${JSON.stringify(f.error)}`);
  console.log(`${f.id} usage: ${JSON.stringify(f.usage)}`);
  if (f.id === 'c1') {
    ask('c2');
    return;
  }
  await bridge.close();
  process.exit(0);
});
EOF
node --input-type=module < /tmp/tuin-smoke-instructions.mjs
```

Expected: `ready, instructions taken: true`; both answers end with PINEAPPLE; each `usage` line has the four numbers. Worth a glance, not a criterion: `cacheRead` on `c2` is above zero when Claude Code served the prompt from cache.

## Criteria coverage
| Criterion | Task | Test that proves it |
| --- | --- | --- |
| 1 | 1 | `test/server.test.js` "a page's instructions follow Tuin's own prompt, and a changed prompt starts a new conversation" |
| 2 | 1 | the same test: the turn of the tab without instructions has the prompt that ends with Tuin's last line |
| 3 | 1 | `test/server.test.js` "an ephemeral send carries the page's instructions" |
| 4 | 1 | "a page's instructions follow Tuin's own prompt…": none → some and some → none each resume nothing |
| 5 | 1 | the same test: a second send under the same instructions resumes |
| 6 | 1 | Not automatable: needs a real Claude Code. The manual check above. |
| 7 | 1 | `test/server.test.js` "ready says when Tuin took the page's instructions" (by code, by token, by another tab's pairing); `test/client.test.js` "instructionsAccepted follows the ready message" |
| 8 | 1 | the same two tests: no field without instructions; `false` for a `ready` without the field |
| 9 | 1 | `test/client.test.js` "instructionsAccepted follows the ready message": `false` before ready and after the connection drops |
| 10 | 1 | `test/client.test.js` "instructions that are too long or not text throw when the client is created" |
| 11 | 1 | `test/server.test.js` "a hello with instructions that are too long, not text or hold a NUL is refused" |
| 12 | 1 | `test/claude.test.js` "a result line's token counts become usage"; `test/server.test.js` "done carries the turn's token counts when Claude Code reported them" |
| 13 | 1 | `test/client.test.js` "send's result carries usage when done has it" |
| 14 | 1 | `test/server.test.js` "done carries the turn's token counts…" (cancelled and crashed turns have none); `test/client.test.js` "send's result carries usage…" (no key without it) |
| 15 | 1 | `test/package.test.js`: `createTuinClient` is a function and `createBridgeClient` is the same one |
| 16 | 1 | Not automatable: README text, read in the diff |
| 17 | 1 | Not automatable: README text, read in the diff |
| 18 | 1 | Not automatable: comments, version and demo pages, read in the diff; `test/package.test.js` still passes |
