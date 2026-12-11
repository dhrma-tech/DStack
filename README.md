<p align="center">
  <a href="#run-locally">
    <img src="docs/readme/hero.webp" alt="DStack: the word DStack and the line Turn a rough web idea into a planned, built project, next to a screenshot of the DStack web page, The AI Workflow Execution Engine, with a terminal preview." width="100%">
  </a>
</p>

<h1 align="center">DStack</h1>

<p align="center">
  <b>Turn a rough web idea into a planned, built project.</b><br>
  <a href="#run-locally"><b>Run it locally →</b></a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="14 of 42 skills complete" src="https://img.shields.io/badge/skills-14_of_42_complete-c97557?style=flat-square&labelColor=1c1917">
  <img alt="Gemini or offline" src="https://img.shields.io/badge/provider-Gemini_or_offline-c97557?style=flat-square&labelColor=1c1917">
  <img alt="TypeScript monorepo" src="https://img.shields.io/badge/TypeScript-pnpm_monorepo-c97557?style=flat-square&labelColor=1c1917">
</p>

<!-- product-summary:start -->
DStack is a CLI-native, API-first workflow orchestration system for software product development. It turns a rough web project idea into a chain of structured artifacts (brief, plan, reviews, design, QA, ship and deploy checks) through **42** registered skills (**14** complete today), each with a defined schema, acceptance criteria and artifact output. It is inspired by Garry Tan's GStack but built around Google's Gemini models, and an offline fake provider lets a fresh clone run without an API key.
<!-- product-summary:end -->

![DStack: the web page headline The AI Workflow Execution Engine, with Open Dashboard and Setup Guide buttons and a terminal preview of an office-hours run.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Idea to plan** | `/office-hours` captures a project brief and seeds memory; `/autoplan` turns it into a phased implementation plan. |
| **Reviews** | Plan reviews from four angles: `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/plan-devex-review`, then `/plan-tune` to apply feedback. |
| **Design** | `/design-consultation`, `/design-shotgun` (three distinct directions), `/design-html` (a self-contained prototype) and `/design-review`. |
| **Build, QA and ship** | `/review` then `/qa`, `/ship` then `/health`, and `/setup-deploy`, `/canary`, `/land-and-deploy` for deployment. |
| **Browser work** | `/browse`, `/scrape`, `/pair-agent` and `/landing-report`; snapshots are prompt-injection scanned before they reach the model. |
| **Safety gates** | `/guard` (read-only tools), `/careful` (approval for every tool call), `/freeze` and `/unfreeze` for deploys. |
| **Memory** | `/learn`, `/retro`, `/setup-memory` and `/context-save` / `/context-restore` checkpoints. |
| **Web UI** | A landing page and a dashboard for workflow stages, skills, runs, artifacts, deploys, benchmarks and learnings. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-cli.webp" alt="The DStack CLI listing its skills, then an offline office-hours run that completes and suggests autoplan next."></td>
    <td width="50%"><img src="docs/readme/screenshot-dashboard.webp" alt="The DStack dashboard with workflow stages from Planning to Deploy, artifact status counts and quick links, before any runs."></td>
  </tr>
</table>

## Run locally

Needs Node.js and pnpm 10. No API key for the offline mode.

```bash
git clone https://github.com/dhrma-tech/DStack.git
cd DStack
pnpm install
pnpm build
pnpm ds --list-skills
DSTACK_PROVIDER=fake pnpm ds /office-hours --idea "Build a product"
```

The last command writes an artifact to `.dstack/artifacts/office-hours/` and suggests `autoplan` next. With pnpm 10, pass arguments straight after the script name (`pnpm ds --list-skills`); an extra `--` is passed through to the CLI as a skill name. In Git Bash on Windows, set `MSYS_NO_PATHCONV=1` so `/office-hours` is not rewritten into a Windows path.

Web UI: `pnpm web` serves the landing page at http://localhost:3000; `pnpm dev` runs the server and the web app together, which the dashboard needs for live data.

**Offline mode.** Every Phase 1 skill runs with the fake provider:

```bash
pnpm ds /office-hours --provider=fake --idea "Dogfood DStack"
pnpm ds /autoplan --provider=fake
pnpm ds /plan-ceo-review --provider=fake
pnpm ds /plan-eng-review --provider=fake
pnpm ds /design-consultation --provider=fake
pnpm ds /design-review --provider=fake
pnpm ds /review --provider=fake
pnpm ds /qa --provider=fake
pnpm ds /ship --provider=fake
```

Set `DSTACK_PROVIDER=fake` once to omit the flag. Fake-provider artifacts are deterministic, schema-valid and include `generated_by: "fake-provider"`, so they are easy to tell apart from live Gemini output.

**Gemini.** Set a key and choose the provider (or pass `--provider=gemini` per command):

```bash
export GEMINI_API_KEY="your-key"
export DSTACK_PROVIDER="gemini"
pnpm ds /office-hours --idea "Build a product"
```

<details>
<summary>All commands</summary>

| Command | What it does |
| --- | --- |
| `pnpm build` | Build every package |
| `pnpm ds <skill>` | Run a skill through the CLI |
| `pnpm test` | Vitest (uses `FakeProvider`, never calls Gemini) |
| `pnpm typecheck` / `pnpm lint` | Type-check and lint every package |
| `pnpm skill:check` | Validate the skill manifests |
| `pnpm backend:smoke` | Smoke test of the backend |
| `pnpm web` / `pnpm server` / `pnpm dev` | Web app, server, or both |

</details>

## How it works

Every skill is a manifest with a schema, acceptance criteria and an artifact output. The CLI loads the skill, runs it against the chosen model provider with the tools it is allowed, validates the result and saves it under `.dstack/artifacts/`, then recommends the next skill. Skills read earlier artifacts, so a plan review builds on the brief and the plan before it. Routing hints for contributors are in [DSTACK.md](DSTACK.md).

| Package | What it holds |
| --- | --- |
| [`@dstack/shared`](packages/shared) | Public contracts, schemas and typed errors |
| [`@dstack/core`](packages/core) | Config, logging, permissions, artifacts, model, tools, prompts and skills |
| [`@dstack/cli`](packages/cli) | The `ds` executable (yargs) |
| [`@dstack/server`](packages/server) | Express API for the web app |
| [`@dstack/web`](packages/web) | Next.js landing page and dashboard |

Models: Gemini through `@google/genai`; tests and offline runs use `FakeProvider`. Browser skills use Playwright.

## Limits

- Of the **42** registered skills, the **14** Phase 1 skills (office-hours through browse) are complete and tested. The **28** Phase 2 skills are partly implemented: some are thin shims and some still throw at runtime because their module is missing. The full status table and known bugs are in [CLAUDE.md](CLAUDE.md).
- Real skill runs started from the web server are still a stub; offline (fake) runs work end to end. As of the last recorded check, `pnpm test` had 382 passing and 12 failing tests.
- Offline mode is for local development and dogfooding; real artifacts need a Gemini API key.
- There is no hosted version; run it locally.
- The dashboard shows live data only when the server runs alongside it (`pnpm dev`).
- The `pnpm ds -- …` form from older docs does not work with pnpm 10; drop the `--`.

## Credits

- Inspired by Garry Tan's GStack.

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

## License

No license has been chosen yet: all rights reserved until the owner adds one.
