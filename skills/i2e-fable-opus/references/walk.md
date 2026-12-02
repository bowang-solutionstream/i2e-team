# Walk the running app

The walk is the main proof of a lean run. It shows that a person can do each
deliverable in the running app, with numbered screenshots and a table that says what
each one proves. The `i2e-sonnet-walker` runs it; the working session reads the
result and completes the proof table.

## Inputs

The packet gives the deliverables (the acceptance scenarios in `spec.md`, and the
steps in `quickstart.md` when it exists), how to start or reach the running app and
its test data, the sizes, the output folder, and the private run directory. Use the
sizes that the spec, plan, or repository names. If none is named, use 1440 × 900.

Use test data only. Do not save a screenshot that shows a secret, a token, or real
personal data.

## Choose the driver

1. The repository's own end-to-end setup, when it has one: a verify skill, a
   Playwright or Cypress suite, or a documented walk command.
2. Otherwise, the Node script below. It needs Node 22 or later and Chrome or
   Chromium; set `CHROME` to the browser's path when it is not in a usual place. It
   drives headless Chrome over the DevTools Protocol with real mouse and key events,
   saves a numbered screenshot at each `shot`, and records the page URL and any
   console errors or uncaught exceptions with each screenshot.

Keep the script in the private run directory, so that the walk can run again after
fixes. A test file in the repository is a separate decision for the working session.

## Walk each deliverable

- Write one block for each deliverable: the steps a person takes, a wait for the
  result, and a screenshot. Wait for a condition with `until`; never use a fixed
  sleep to make a step pass.
- Click with `click`, which fails when another element covers the target, as it
  would for a person. Type with `type` into the focused field, and press keys with
  `press`.
- After the deliverables, leave each stateful screen and come back: another tab,
  another record, a reload. Take a screenshot of what is kept or lost.
- Show each error, empty state, or message that the change adds, where the test data
  can reach it.
- Look at each screenshot. A screenshot that does not show the deliverable working is
  a FAIL, with one line on what it shows. Report console errors that the change could
  cause.

## DevTools Protocol script

Start from this script, and replace the example walk at the end.

```js
// Walk the running app in headless Chrome over the DevTools Protocol. Needs Node 22 or later.
// Usage: APP_URL=http://localhost:5173 node walk.mjs <screenshot-folder> <trace-file>
import { spawn } from 'node:child_process';
import { existsSync, mkdirSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const [OUT, TRACE] = process.argv.slice(2);
const BASE = process.env.APP_URL ?? 'http://localhost:5173';
const CHROME = process.env.CHROME ?? [
  '/Applications/Google Chrome.app/Contents/MacOS/Google Chrome',
  '/usr/bin/google-chrome', '/usr/bin/chromium', '/usr/bin/chromium-browser',
].find(existsSync);
mkdirSync(OUT, { recursive: true });
const profile = mkdtempSync(join(tmpdir(), 'walk-'));
const chrome = spawn(CHROME, ['--headless=new', '--remote-debugging-port=0', `--user-data-dir=${profile}`,
  '--no-first-run', '--no-default-browser-check', 'about:blank'], { stdio: 'ignore' });
const pause = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Chrome writes the port it chose to DevToolsActivePort in its profile.
let port;
for (let i = 0; i < 100 && !port; i++) {
  await pause(100);
  try { port = readFileSync(join(profile, 'DevToolsActivePort'), 'utf8').split('\n')[0]; } catch {}
}
const targets = await (await fetch(`http://127.0.0.1:${port}/json/list`)).json();
const ws = new WebSocket(targets.find((target) => target.type === 'page').webSocketDebuggerUrl);
await new Promise((resolve) => ws.addEventListener('open', resolve, { once: true }));

let next = 0;
const pending = new Map();
const waiters = [];
const errors = [];
ws.addEventListener('message', ({ data }) => {
  const msg = JSON.parse(data);
  if (pending.has(msg.id)) {
    const { resolve, reject } = pending.get(msg.id);
    pending.delete(msg.id);
    if (msg.error) reject(new Error(msg.error.message)); else resolve(msg.result);
  } else if (msg.method === 'Runtime.exceptionThrown') {
    const details = msg.params.exceptionDetails;
    errors.push(details.exception?.description ?? details.text);
  } else if (msg.method === 'Runtime.consoleAPICalled' && msg.params.type === 'error') {
    errors.push(msg.params.args.map((arg) => arg.value ?? arg.description).join(' '));
  } else {
    for (const waiter of [...waiters]) waiter(msg);
  }
});
const send = (method, params = {}) => new Promise((resolve, reject) => {
  pending.set(++next, { resolve, reject });
  ws.send(JSON.stringify({ id: next, method, params }));
});
const event = (method) => new Promise((resolve) => {
  const waiter = (msg) => {
    if (msg.method === method) { waiters.splice(waiters.indexOf(waiter), 1); resolve(msg.params); }
  };
  waiters.push(waiter);
});
async function value(expression) {
  const { result, exceptionDetails } = await send('Runtime.evaluate',
    { expression, awaitPromise: true, returnByValue: true });
  if (exceptionDetails) throw new Error(exceptionDetails.exception?.description ?? exceptionDetails.text);
  return result.value;
}

// Wait until a page expression is true, checking every 100 ms; fail after the timeout.
async function until(expression, timeout = 10000) {
  const end = Date.now() + timeout;
  while (!(await value(expression))) {
    if (Date.now() > end) throw new Error(`Timed out waiting for: ${expression}`);
    await pause(100);
  }
}
const size = (width, height) => send('Emulation.setDeviceMetricsOverride',
  { width, height, deviceScaleFactor: 1, mobile: width < 600 });
async function go(path) {
  const loaded = event('Page.loadEventFired');
  await send('Page.navigate', { url: new URL(path, BASE).href });
  await loaded;
}
async function reload() {
  const loaded = event('Page.loadEventFired');
  await send('Page.reload');
  await loaded;
}
// Click the centre of the element that a page expression returns, as a mouse would.
async function click(expression) {
  const box = await value(`(() => {
    const element = ${expression};
    if (!element) return null;
    element.scrollIntoView({ block: 'center' });
    const rect = element.getBoundingClientRect();
    const x = rect.x + rect.width / 2, y = rect.y + rect.height / 2;
    const hit = document.elementFromPoint(x, y);
    return { x, y, hit: !!hit && (hit === element || element.contains(hit)) };
  })()`);
  if (!box) throw new Error(`Nothing to click: ${expression}`);
  if (!box.hit) throw new Error(`Another element covers: ${expression}`);
  for (const type of ['mouseMoved', 'mousePressed', 'mouseReleased']) {
    await send('Input.dispatchMouseEvent', { type, x: box.x, y: box.y, button: 'left', clickCount: 1 });
  }
}
// An expression for the first control whose visible text is exactly `text`.
const byText = (text, selector = 'button, a, [role=button], [role=tab], [role=menuitem], label, summary') =>
  `[...document.querySelectorAll(${JSON.stringify(selector)})].find((e) => e.innerText.trim() === ${JSON.stringify(text)})`;
const type = (text) => send('Input.insertText', { text });
const KEYS = { Enter: 13, Tab: 9, Escape: 27, Backspace: 8, ArrowUp: 38, ArrowDown: 40 };
async function press(key) {
  const base = { key, code: key, windowsVirtualKeyCode: KEYS[key] };
  await send('Input.dispatchKeyEvent', { type: 'keyDown', ...base, ...(key === 'Enter' ? { text: '\r' } : {}) });
  await send('Input.dispatchKeyEvent', { type: 'keyUp', ...base });
}
const trace = [];
let shots = 0;
async function shot(name, note) {
  const { data } = await send('Page.captureScreenshot', { format: 'png' });
  const file = `${++shots}-${name}.png`;
  writeFileSync(join(OUT, file), Buffer.from(data, 'base64'));
  trace.push({ file, note, url: await value('location.href'), errors: errors.splice(0) });
}

try {
  await send('Page.enable');
  await send('Runtime.enable');
  await size(1440, 900);
  // The walk: one block for each deliverable, ending in a screenshot. Replace this example.
  await go('/notes');
  await click(byText('New note'));
  await click(`document.querySelector('input[name=title]')`);
  await type('Groceries');
  await press('Enter');
  await until(`document.body.innerText.includes('Saved')`);
  await shot('note-saved', 'Deliverable 1: saving shows the new note.');
  await reload();
  await until(`document.body.innerText.includes('Groceries')`);
  await shot('note-kept-after-reload', 'The new note is still there after a reload.');
} catch (error) {
  await shot('failure', String(error)).catch(() => {});
  trace.push({ failed: String(error) });
  process.exitCode = 1;
} finally {
  writeFileSync(TRACE, `${JSON.stringify(trace, null, 2)}\n`);
  ws.close();
  const exited = new Promise((resolve) => chrome.once('exit', resolve));
  chrome.kill();
  await exited;
  rmSync(profile, { recursive: true, force: true });
}
```

A step that fails saves a `failure` screenshot, records the error in the trace, and
ends the walk with exit code 1. Keep the trace file in the private run directory.

## The proof table

Write `README.md` in the output folder. Hosts such as GitHub show it under the folder's
file list, so the table and the screenshots read as one page.

```markdown
# Walk: <feature>

App <URL> at commit <short SHA>, headless Chrome <version>, 1440 × 900, <date>.

| # | Deliverable | Steps | Screenshots | Result |
| --- | --- | --- | --- | --- |
| 1 | <scenario from spec.md> | Open Notes, select New note, type a title, press Enter | [1](1-note-saved.png) | PASS: the saved note shows its title |

## Leave and come back

| Screen | How the walk left | What came back | Screenshot |
| --- | --- | --- | --- |
| Notes | Reload | The new note is kept | [2](2-note-kept-after-reload.png) |

## Messages

<each error, empty state, or message the change adds, and its screenshot or why the test data cannot reach it>

## Not walked

<each deliverable or step that was not walked, and why>

## Screenshots

### 1. Note saved

![Note saved](1-note-saved.png)
```

## Run it again

After fixes, the working session continues the same walker to run the walk again on
the final candidate. Replace the screenshots, and update the commit and results in
`README.md`. A screenshot from an earlier candidate is not proof for the final one.
