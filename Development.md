# Development Guide

This page covers the developer tooling added to PhDFlow for testing and AI-assisted development.

---

## Running the App

```bash
npm start          # production mode
npm run dev        # with Node.js inspector (--inspect)
```

---

## Tests (Playwright)

PhDFlow has an end-to-end test suite powered by [Playwright](https://playwright.dev/), testing the Electron app directly.

```bash
npm test
```

Tests live in `tests/`. The shared launch helper (`tests/helpers/launch.js`) spins up the app against a temporary userData directory with a pre-seeded auth file, so tests never touch your real data.

**Current coverage** (`tests/smoke.spec.js`):

- App launches and shows login screen
- Login with test password
- Profile name loaded correctly
- Navigation to Dashboard, Projects, Library, Todos, Notes
- Global search opens and closes (Ctrl+K)

**Adding a new test file:**

```js
// tests/my-feature.spec.js
const { test, expect } = require('@playwright/test')
const { launchApp, login, closeApp } = require('./helpers/launch')

test.describe.configure({ mode: 'serial' })

test.describe('my feature', () => {
  let electronApp, page

  test.beforeAll(async () => {
    electronApp = await launchApp()
    page = await electronApp.firstWindow()
    await page.waitForLoadState('domcontentloaded')
    // login() skips the login screen — remove it if you want to test auth itself
    await login(page)
  })

  test.afterAll(async () => { await closeApp(electronApp) })

  test('does something', async () => {
    await page.click('#nav-todos')
    await expect(page.locator('#view-content')).toBeVisible()
  })
})
```

---

## Dev Agents (Ollama-powered, fully local)

PhDFlow ships a multi-agent CLI that runs entirely locally via [Ollama](https://ollama.com). No API key, no internet connection, no paid service required.

### Setup (one-time)

1. **Install Ollama** — download from [ollama.com](https://ollama.com) and run the installer.
2. **Pull the model:**
   ```bash
   ollama pull qwen2.5-coder:7b
   ```
   This downloads ~4.7 GB once and caches it locally.
3. Ollama starts automatically in the background — no manual `serve` needed.

### Running agents

```bash
npm run agents -- <workflow> <input>
# or directly:
python agents\phdflow_agents.py <workflow> <input>
```

### Workflows

| Workflow | Agents | Use it for |
|---|---|---|
| `brainstorm <topic>` | PhD User → PM → Developer | Ideating and scoping new features |
| `investigate <error>` | Bug Hunter → Developer | Diagnosing bugs and planning fixes |
| `test-gen <feature>` | PM → QA Tester | Generating Playwright test stubs |
| `review <change>` | Developer → Bug Hunter → QA Tester | Reviewing code before committing |

### Examples

```bash
# Feature brainstorm
npm run agents -- brainstorm "smarter deadline reminders in todos"

# Bug investigation
npm run agents -- investigate "app freezes when importing a 50-page PDF"

# Generate test stubs
npm run agents -- test-gen "create a project and add a milestone"

# Review a change (three input modes)
npm run agents -- review "added collapsible sections to projects view"
git diff HEAD | python agents\phdflow_agents.py review
python agents\phdflow_agents.py review --file my.diff
```

Session outputs are saved as markdown to `agents/sessions/` (git-ignored).

### Hardware limits

The CLI is intentionally conservative with GPU resources:

| Option | Value | Reason |
|---|---|---|
| `num_gpu` | 25 | Safe layer count for RTX 4050 6 GB — keeps ≥1 GiB VRAM free |
| `num_ctx` | 4096 | Bounds the KV cache; prevents VRAM creep on long inputs |
| `num_predict` | 600 | Caps each agent's output; prevents runaway generation |
| `MAX_DIFF_CHARS` | 6 000 | Keeps diffs within the context window with headroom for history |

Do not raise `num_gpu` beyond what Ollama's own memory estimator reports as safe — the CLI enforces the value Ollama computed, not a user override.

> **Performance:** ~26 tok/s on an RTX 4050 Laptop GPU with safe settings. Each agent call takes roughly 20–40 seconds; the `review` workflow (3 agents) completes in about 2 minutes.

---

## Building a Release

```bash
npm run build:css   # regenerate Tailwind CSS
npm run build       # build .exe via electron-builder → dist/
```

See [Releases](https://github.com/PhDMax/phdflow/releases) for the published installers.
