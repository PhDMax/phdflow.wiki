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

PhDFlow ships a multi-agent CLI powered by [Ollama](https://ollama.com). Everything runs on your machine — no API key, no internet connection, no paid service.

### Setup (one-time)

1. **Install Ollama** — download from [ollama.com](https://ollama.com) and run the installer.
2. **Pull the model:**
   ```bash
   ollama pull qwen2.5-coder:7b
   ```
   Downloads ~4.7 GB once and caches it locally. Ollama auto-starts in the background after that.

### The cast

Seven agents in two groups:

**Pipeline agents** — run automatically in sequence inside each workflow:

| Agent | Role |
|---|---|
| Researcher (Alex) | PhD student voice — grounds feedback in concrete daily workflows |
| Product Manager (Sam) | Turns user pain into structured specs |
| Sr. Engineer (Jordan) | Feasibility, IPC architecture, effort estimates |
| QA Engineer (Riley) | Playwright test stubs, risk-prioritised |
| Security Engineer (Morgan) | IPC boundary analysis, root cause, exploitability |

**Discussion agents** — talk directly with you:

| Agent | Role |
|---|---|
| CTO (Dr. Victoria Marsh) | Tech strategy, build-vs-integrate decisions, architectural trade-offs |
| Principal Engineer (Noa Peretz) | Concrete system design, IPC patterns, implementation pitfalls |

Every agent has an enforced output structure so responses are consistent and skimmable (e.g. the Sr. Engineer always produces ASSESSMENT / ARCHITECTURE / CODE QUALITY / GAPS / EFFORT; the Security Engineer always produces SYMPTOM / ROOT CAUSE / WHY IT HAPPENS / EXPLOITABILITY / FIX / VERIFY).

### Workflows

**Pipeline workflows** — automated chains, no interaction needed:

| Workflow | Chain | Use it for |
|---|---|---|
| `brainstorm <topic>` | Researcher → PM → Sr. Engineer | Ideating and scoping a feature |
| `investigate <error>` | Security Eng → Sr. Engineer | Diagnosing a bug and planning the fix |
| `test-gen <feature>` | PM → QA Engineer | Generating Playwright test stubs |
| `review <change>` | Sr. Engineer → Security Eng → QA Engineer | Pre-commit code review |

**Discussion workflows** — you drive the conversation:

| Workflow | Panel | Use it for |
|---|---|---|
| `discuss <topic>` | CTO + Principal Engineer | One-shot strategic + technical panel |
| `discuss --chat <topic>` | CTO + Principal Engineer | Interactive back-and-forth; type follow-ups after each round, Enter or `done` to finish |

### Examples

```bash
# Pipeline
python agents\phdflow_agents.py brainstorm "smarter deadline reminders in todos"
python agents\phdflow_agents.py investigate "app freezes when importing a 50-page PDF"
python agents\phdflow_agents.py test-gen "create a project and add a milestone"
python agents\phdflow_agents.py review "added collapsible sections to projects view"
git diff HEAD | python agents\phdflow_agents.py review
python agents\phdflow_agents.py review --file my.diff

# Discussion (one-shot)
python agents\phdflow_agents.py discuss "should we add a plugin system?"

# Discussion (interactive)
python agents\phdflow_agents.py discuss --chat "how should we handle app updates?"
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

Do not raise `num_gpu` beyond what Ollama's own memory estimator reports as safe — the CLI uses the value Ollama computed, not a user override.

> **Performance:** ~26 tok/s on an RTX 4050 Laptop GPU. Each agent call takes roughly 20–40 seconds; the `review` and `discuss` workflows (3 agents each) complete in about 2 minutes.

---

## Building a Release

```bash
npm run build:css   # regenerate Tailwind CSS
npm run build       # build .exe via electron-builder → dist/
```

See [Releases](https://github.com/PhDMax/phdflow/releases) for the published installers.
