# Task 1: Ephemeral sends

**Delivers:**
- 2: an ephemeral send calls `onDelta` and `onStep`, can call the page's tools, can be cancelled, and resolves with `{ ok, text }` or an error, the same as any send.
- 3: for an ephemeral send Claude Code is started without being asked to resume any session.
- 4: after kept sends, an ephemeral send, then a send without the option: that last send continues the same conversation the kept sends were in.
- 5: when the only earlier send was ephemeral, a send without the option starts a new conversation and resumes nothing.
- 6: a page that never passes the option gets Claude Code started with the same arguments as in 0.4.0.
- 7: a `chat` message whose `ephemeral` is anything other than `true` is a kept send.
- 8: `client.send` without the option, or with `ephemeral: false`, sends a `chat` message with no `ephemeral` field.
- 9: the README's "Add it to your web app" shows `ephemeral: true` on `send`, says such a send leaves no conversation file, does not continue the conversation and is not remembered by it, and says Tuin 0.4.0 or older ignores the option and still saves.
- 10: the README's list of what stays on disk and its line on how Claude Code is started both say what differs for an ephemeral send.
- 11: `package.json` and `package-lock.json` say 0.5.0, the protocol version is still 1, the `chat` message in `client/protocol.js` documents the new optional field, nothing there is removed or renamed.

(Criterion 1 is the developer's manual check in the plan's README; nothing to build for it here.)

**Owns:** `src/agents/claude.js`, `src/server.js`, `client/index.js`, `client/protocol.js`, `test/fixtures/fake-claude.js`, `test/claude.test.js`, `test/server.test.js`, `test/client.test.js`, `README.md`, `package.json`, `package-lock.json`
**Consumes:** none.
**Produces:** none.
**Kind:** transcription

Do not commit, push or publish.

- [ ] **Step 1: write the failing tests**

  `test/fixtures/fake-claude.js`: the fake agent exits with "unknown option" for a flag it does not know, so teach it the new one. Replace the `BOOL_FLAGS` line with:

  ```js
  const BOOL_FLAGS = new Set([
    '-p', '--verbose', '--include-partial-messages', '--strict-mcp-config', '--restricted', '--no-session-persistence',
  ]);
  ```

  `test/claude.test.js`: add after the test "resume id is passed; the system prompt replaces the default one":

  ```js
  test('ephemeral asks Claude Code to save no session, and never resumes', () => {
    const a = buildClaudeArgs({ mcpConfigPath: '/m.json', resumeSessionId: 'abc', ephemeral: true });
    assert.ok(a.includes('--no-session-persistence'));
    assert.ok(!a.includes('--resume'));
    assert.ok(!buildClaudeArgs({ mcpConfigPath: '/m.json' }).includes('--no-session-persistence'));
  });
  ```

  `test/server.test.js`: add before the test "a project that is unpaired and pairs again starts a new conversation". `bridgeFor`, `pairApp`, `makeHome`, `fs` and `path` are already in the file. The fake agent answers `echo: <text>`, with `resumed:<session id> ` in front when Tuin asked it to resume.

  ```js
  test('an ephemeral chat saves no session, does not resume, and leaves the conversation as it was', async (t) => {
    const logFile = path.join(makeHome(), 'agent.log');
    const bridge = await bridgeFor(t, { env: { FAKE_CLAUDE_LOG: logFile } });
    const page = await pairApp(bridge);
    page.send({ t: 'chat', id: 'c1', text: 'one' });
    await page.next('done');
    page.send({ t: 'chat', id: 'c2', text: 'two' });
    const kept = (await page.next('done')).text.split(' ')[0]; // "resumed:<session id>"
    assert.ok(kept.startsWith('resumed:'), kept);
    page.send({ t: 'chat', id: 'c3', text: 'alone', ephemeral: true });
    const alone = await page.next('done');
    assert.equal(alone.ok, true);
    assert.equal(alone.text, 'echo: alone');
    page.send({ t: 'chat', id: 'c4', text: 'four' });
    assert.equal((await page.next('done')).text.split(' ')[0], kept);
    const runs = fs.readFileSync(logFile, 'utf8').trim().split('\n').map((l) => JSON.parse(l));
    assert.deepEqual(runs.map((r) => r.argv.includes('--no-session-persistence')), [false, false, true, false]);
  });

  test('a send after an ephemeral one resumes nothing', async (t) => {
    const bridge = await bridgeFor(t);
    const page = await pairApp(bridge);
    page.send({ t: 'chat', id: 'c1', text: 'alone', ephemeral: true });
    await page.next('done');
    page.send({ t: 'chat', id: 'c2', text: 'two' });
    assert.equal((await page.next('done')).text, 'echo: two');
  });

  test('only ephemeral: true makes a send ephemeral', async (t) => {
    const logFile = path.join(makeHome(), 'agent.log');
    const bridge = await bridgeFor(t, { env: { FAKE_CLAUDE_LOG: logFile } });
    const page = await pairApp(bridge);
    for (const [i, ephemeral] of [false, 'true', 1, null].entries()) {
      page.send({ t: 'chat', id: `c${i}`, text: 'kept', ephemeral });
      await page.next('done');
    }
    const runs = fs.readFileSync(logFile, 'utf8').trim().split('\n').map((l) => JSON.parse(l));
    assert.equal(runs.length, 4);
    assert.equal(runs.filter((r) => r.argv.includes('--no-session-persistence')).length, 0);
  });
  ```

  `test/client.test.js`: add before the test "send adds up delta chunks, so onDelta gets the text so far, and resolves done". `stubBridge` and `mk` are already in the file.

  ```js
  test('send puts ephemeral on the chat message only when asked', async () => {
    const chats = [];
    const b = await stubBridge((f, ws) => {
      if (f.t === 'hello') b.send(ws, { t: 'ready', projectId: 'p', agent: 'claude' });
      if (f.t === 'chat') {
        chats.push(f);
        b.send(ws, { t: 'done', id: f.id, ok: true, text: '' });
      }
    });
    const c = mk(b.port);
    assert.equal(await c.connect(), 'ready');
    await c.send('kept');
    await c.send('alone', { ephemeral: true });
    await c.send('off', { ephemeral: false });
    assert.deepEqual(chats.map((f) => 'ephemeral' in f), [false, true, false]);
    assert.equal(chats[1].ephemeral, true);
    c.close();
    await b.close();
  });
  ```

- [ ] **Step 2: run them**, one file at a time, with a time limit (a failing client test leaves its stub server open and the run never ends without one):

  ```sh
  node --test --test-timeout=20000 test/claude.test.js
  node --test --test-timeout=20000 test/server.test.js
  node --test --test-timeout=20000 test/client.test.js
  ```

  Expected: FAIL in each file, the new tests only.
  - `claude.test.js`: "ephemeral asks Claude Code to save no session, and never resumes" (the flag is missing).
  - `server.test.js`: "an ephemeral chat saves no session…" (the answer is `resumed:… echo: alone`) and "a send after an ephemeral one resumes nothing" (the answer is `resumed:… echo: two`). "only ephemeral: true makes a send ephemeral" already passes: it pins what must not change.
  - `client.test.js`: "send puts ephemeral on the chat message only when asked". If the client run does not end by itself, stop it; the failure is already printed.

- [ ] **Step 3: minimal implementation**

  `src/agents/claude.js`, the signature of `buildClaudeArgs`:

  ```js
  export function buildClaudeArgs({ mcpConfigPath, resumeSessionId, systemPrompt, ephemeral }) {
  ```

  and its last line before `return args;`, replacing `if (resumeSessionId) args.push('--resume', resumeSessionId);`:

  ```js
    // Ephemeral: Claude Code saves no session file, so the turn can neither resume nor be resumed.
    if (ephemeral) args.push('--no-session-persistence');
    else if (resumeSessionId) args.push('--resume', resumeSessionId);
  ```

  `src/server.js`, four lines:

  ```js
  // the signature of startTurn
    function startTurn(tab, id, text, ephemeral) {

  // in startTurn, the call of buildClaudeArgs gains one property
      const args = buildClaudeArgs({
        mcpConfigPath,
        resumeSessionId: state.sessionId,
        systemPrompt: systemPromptFor(tab.name, tab.origin),
        ephemeral,
      });

  // in startTurn's onEvent, the 'session' case
          case 'session':
            if (!ephemeral && !turn.sessionReset) state.sessionId = ev.id;
            break;

  // the last line of onChat
      startTurn(tab, frame.id, frame.text, frame.ephemeral === true);
  ```

  `client/index.js`, in `send`: the signature, and the `chat` message built before it is sent (replacing `if (!rawSend({ t: FromPage.CHAT, id, text })) {`):

  ```js
      send(text, { onDelta, onStep, ephemeral } = {}) {
  ```

  ```js
          const frame = { t: FromPage.CHAT, id, text };
          if (ephemeral) frame.ephemeral = true;
          if (!rawSend(frame)) {
  ```

  `client/protocol.js`, the comment at the top: replace the line `//   chat   { t, id, text }` with:

  ```js
  //   chat   { t, id, text, ephemeral? }
  //     ephemeral: true runs this turn on its own: no session file is saved, it does not continue
  //     the conversation, and the conversation does not remember it.
  ```

  Change nothing else in that file.

- [ ] **Step 4: run everything** — `npm test`; expected: PASS, 200 tests (195 before, five new), 0 failed.

- [ ] **Step 5: the README**, four places in `README.md`.

  1. "Unpair", the third bullet of the list of what stays on disk. Add one sentence at its end, so it reads:

     ```markdown
     - Claude Code's own transcripts of the project's conversations, with the page's tool results, under `~/.claude/projects/` in a folder whose name ends in `scratch-<id>`. A send made with `ephemeral: true` adds none.
     ```

  2. "Add it to your web app": directly after the code block that ends with `// client.cancel(turn.id); client.newConversation();`, and before "To let the user disconnect…", add:

     ````markdown
     Claude Code saves each conversation as a file on the user's computer; that file is what lets the next send continue it. For a send that needs no memory, ask for none to be saved:
     ```js
     const result = await client.send('Summarise this note.', { ephemeral: true });
     ```
     An ephemeral send leaves no conversation file. It stands on its own: it does not continue the page's conversation, and the conversation does not remember it, so the next send without the option carries on from the last kept send. A page that keeps its own history can make every send ephemeral. Tuin 0.4.0 or older ignores the option and still saves the conversation.
     ````

  3. "Protocol": add one sentence at the end of the paragraph:

     ```markdown
     0.5.0 adds the optional `ephemeral` on the `chat` message; older versions of Tuin ignore it.
     ```

  4. "Security model", the bullet that starts "Claude Code is started as": replace `plus `--resume <session>` for a follow-up.` with:

     ```markdown
     plus `--resume <session>` for a follow-up, or `--no-session-persistence` in its place for an ephemeral send.
     ```

- [ ] **Step 6: the version** — `npm version 0.5.0 --no-git-tag-version`; it changes `package.json` and both version lines of `package-lock.json` and makes no commit and no tag. Then `npm test` once more; expected: PASS, 200 tests.

- [ ] Commit message, for when Jenish asks for the commit: `feat: a page can make a send that leaves no conversation file`
