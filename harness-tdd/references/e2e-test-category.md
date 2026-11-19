# E2E testing category

Use E2E tests only when the change affects Web UI behavior. Do not add or run E2E tests for pure backend logic, CLI behavior, library code, data transforms, or other changes that can be covered by unit or integration tests.

## Tooling

Use `ego-browser` for every E2E test. Do not use `agent-browser`.

Before any browser task, run:

```bash
ego-browser skill
```

Follow the printed guide for the installed ego lite version where it differs from remembered usage. If the final line `[ego-browser:skill] end of guide` is missing, the output was truncated: save it to a file and read it in parts, for example `ego-browser skill > "$TMPDIR/ego-browser-skill.md"`.

If `ego-browser` is not found or `skill` is an unknown command, read `references/install.md` in the ego-browser skill directory and follow its link for your operating system.

Ego-browser is not driven by per-action CLI subcommands. Pass a JavaScript script to the embedded Node runtime:

```bash
ego-browser nodejs <<'EOF'
const task = await taskSpace("inspect example page");
const page = task.page("p1");
await page.goto("https://example.com");
console.log(await page.snapshot());
EOF
```

Constraints that follow from this model:

- The script runs in Node.js, not in the web page. Browser-side JavaScript belongs inside `page.evaluate()`; do not use page globals such as `window` or `document` in the script itself.
- Use only the TaskSpace, Page, FileChooser, mouse, and keyboard APIs printed by `ego-browser skill`. Do not guess Playwright-style methods such as `locator()`, `getByRole()`, `context()`, or `expect()`, and do not import Playwright or launch another browser. When no listed API covers an operation, use `page.evaluate()` or `page.cdp()`.
- Scripts do not run in your shell's working directory and do not inherit its environment variables. Write every input (URLs, credentials the user gave, file paths) directly into the script, and use absolute paths for every file it reads or writes.
- Every invocation starts a new Node.js process: JavaScript variables do not persist between invocations, but task spaces, tabs, and Page labels do.

## Task space and connection

One user goal keeps one TaskSpace across replies while that space exists. Never create a new TaskSpace to recover from a stuck, blocked, or timed-out page; recover within the existing space, and if it cannot continue, stop and ask the user.

Begin the first script of each reply by choosing the space: create a new space with a descriptive goal name for a new goal, or resume the space printed by your last reply about the same goal (prefer its numeric id once you have it):

```js
const SPACE_ID = null; // numeric id printed earlier for this goal, or null for a new goal
const entry =
  SPACE_ID === null
    ? undefined
    : (await listTaskSpaces()).find((s) => s.id === SPACE_ID);
const task = !entry
  ? await taskSpace("descriptive goal name")
  : entry.ownership === "user"
    ? await claimTaskSpace(SPACE_ID)
    : entry.ownership === "agentDelegatedToUser"
      ? await takeOverTaskSpace(SPACE_ID)
      : await taskSpace(SPACE_ID);
const page =
  (await task.pages())[0] ?? (await task.adopt((await task.tabs())[0].page));
console.log({ taskSpaceId: task.spaceId, page: page.label });
```

Notes:

- A new task space starts with Page `p1`; navigate it with `goto()` instead of opening a new Page for every URL. Reuse Pages and close Agent-created Pages with `page.close()`; never close user-created or unknown-origin tabs.
- ego-browser runs in the user's ego lite browser and can use websites the user is already logged into, so no separate attach step, remote-debugging approval, or dedicated debugging profile is needed. Do not inspect or select browser profiles unless the user explicitly requests a particular profile.
- When the user must act in the browser (login without credentials they gave, CAPTCHA, 2FA, permission prompts), call `await task.handOff()`, end the round, and explain what they should do. Do not guess credentials or work around it. After they confirm, resume the same space with `takeOverTaskSpace(<id>)`.

End each reply's browser work with `finish()` in a separate last script, run only after earlier output shows the test is done:

```js
const task = await taskSpace(7); // the taskSpaceId printed earlier in this reply
await task.finish({ keep: [] });
```

Default to `keep: []`. Keep only the result Page (for example `keep: ["p2"]`) when the user explicitly asks, or when the result must remain in the browser for them to view or continue. Do not call `finish()` when the task stops for user control or an error.

## Screenshot output

Every E2E test must produce screenshots. Store them under the project root in:

```text
e2e/<subject>-<YYYY-MM-DD>/
```

Choose `<subject>` from the issue, task, or plan title and convert it to lowercase kebab-case. If there is no clear title, derive the subject from the user's request. Use the current local date for `<YYYY-MM-DD>`.

Name screenshots with a two-digit step number and a short state name:

```text
e2e/<subject>-<YYYY-MM-DD>/01-before.png
e2e/<subject>-<YYYY-MM-DD>/02-after-action.png
e2e/<subject>-<YYYY-MM-DD>/03-success.png
```

`page.screenshot()` requires an absolute `path` and rejects relative paths, so resolve the project root to an absolute path before writing the script and create the screenshot directory first (for example with `mkdir -p` in the shell, or `node:fs/promises` inside the script):

```js
await page.screenshot({ path: "/absolute/project/e2e/<subject>-<YYYY-MM-DD>/01-before.png" });
```

Capture screenshots at key states: before the interaction, after important user actions, and at the success or failure state that proves the behavior. Inspect each screenshot with an image-viewing tool. If `page.screenshot()` fails with `EGO_PAGE_UNRESPONSIVE`, retry at most once.

## Web UI flow

1. Start the application if it is not already running.
2. Run `ego-browser skill`, then create or resume the task space for this goal as described above, and note the printed `taskSpaceId` and Page label.
3. Navigate with `page.goto(<url>)`, then wait for an observable condition (`waitForLoadState()`, `waitForSelector()`, `waitForURL()`, or `waitForFunction()`) instead of a fixed delay.
4. Create the screenshot directory and capture the initial state with an absolute path, for example `01-before.png`.
5. Take a `page.snapshot()` to find interactive elements. Prefer semantic selectors and snapshot refs (`@21`, `text=...`, `loc=role:...`, `loc=css:...`); use screenshots with mouse/keyboard coordinates only when useful DOM semantics are unavailable.
6. Interact with the UI using methods from the latest snapshot, such as `page.click()`, `page.fill()`, `page.press()`, or `page.selectOption()`. When the current state is enough to plan several actions, complete them in one script invocation, keep the wait for the final expected state and the next snapshot in that same invocation, and print the snapshot last.
7. Re-snapshot after navigation, form submits, modal opens, or dynamic re-renders, because refs become stale after page changes. If an action does not produce the expected result, inspect the current page before retrying; do not blindly repeat it or immediately fall back to coordinates or raw CDP.
8. Capture key intermediate and final screenshots in the same screenshot directory, and verify the success or failure state from the snapshot or screenshot before finishing. Once the page clearly shows the expected result, stop; do not re-confirm it through multiple surfaces.
9. Finish with `task.finish({ keep: [] })` in a separate last script, unless the result Page must stay open for the user.

Example round:

```bash
ego-browser nodejs <<'EOF'
const task = await taskSpace("verify login flow");
const page = task.page("p1");
await page.goto("http://localhost:3000/login");
await page.screenshot({ path: "/absolute/project/e2e/login-2026-01-01/01-before.png" });
console.log(await page.snapshot());
EOF
```

## Electron desktop UI

ego-browser automates Chromium web pages; it does not automate native Electron windows, trays, or native dialogs.

- If the Electron app's renderer is reachable as a URL (for example a dev server), test that URL with ego-browser following the Web UI flow above, and record in the final response that only the renderer was covered, not the native window shell.
- If the scenario requires the native Electron window and no renderer URL is available, do not substitute another browser tool. Use the app's own Electron test harness if the project has one; otherwise stop and tell the user ego-browser cannot cover that scenario.
