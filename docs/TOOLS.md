# Choose tools for the job

Version 0.4 adds [16 integration routes](../integrations/README.md), project-local setup through `tools/integrations.py`, and [Doppler injection](DOPPLER.md). Selected third-party skill sources are now bundled; the executable dependencies remain optional. The core prerequisite guidance below still applies.

Run `python -B tools/preflight.py` for executable presence only. It cannot confirm login, quota or runtime health. Nothing is installed or connected automatically.

| Tool | Use | Needed for |
|---|---|---|
| Python 3.11+ | Bundled standard-library utilities | Local commands and Python example |
| Git | Deliberate version control | Optional |
| Node.js and npm | JavaScript and browser tooling | Optional web work |
| ripgrep (rg) | Scoped text search | Optional local retrieval |
| GitHub CLI (gh) | Public repository discovery | Agent Search network mode |
| uv | Python environments and packages | Optional external tools |
| Playwright CLI | AI-driven browser operations/screenshots | Optional browser QA |
| Playwright Test | Repeatable browser assertions | Optional browser example |
| Agent Reach | Supported public web/social research | Optional external research |

## Agent Search is included

`python -B tools/agent_search.py "browser testing" --limit 5` previews discovery.
Add `--run` when you want a public GitHub search. Results are review signals, not endorsements. Read `.claude/skills/agent-search/SKILL.md`. No result is installed or executed.

## Playwright has two separate uses

The interactive CLI's upstream repository is Microsoft / playwright-cli; its package is `@playwright/cli`. Read its current official README for installation and requirements. The CLI is separate from Playwright Test.

The `examples/browser-check/` README supplies optional Test setup and a synthetic test. Packages and browser binaries are separate downloads. Use a separate test browser; never copy another person's cookies or profile.

## Agent Reach is optional

Identify its upstream repository as Panniantong / Agent-Reach. Read its current installation guide. That guide uses a GitHub release via uv and warns that a similarly named PyPI package is unrelated. Do not guess packages by name.

After your own installation, follow upstream setup/health checks and enable only needed channels. Availability can change. Keep credentials in supported local secret storage, never in prompts or the Knowledge register. Use [RESEARCH.md](RESEARCH.md) for evidence handling.

## Keep installation deliberate

Use the publisher's current official documentation, confirm exact package/repository, inspect permissions/licence and install only what you need. This release embeds no third-party installer, remote asset, owner endpoint or external document dependency.

Public research sends your chosen queries to external services. Do not include private client information, unreleased plans or confidential source text.

## Reviewed 18 December 2026

Public repositories were read and not installed. This review does not replace the core skills, and it does not turn an optional integration into an always-on pack.

| Candidate | Decision |
|---|---|
| walidboulanouar/freefall | A separate screen app for clicking through real software. It is not the coder, and it is not part of this kit. The Windows build reviewed that day was an unsigned preview. Keep client files and secrets off that screen. |
| QwinkleTee/fastsh | One Windows command helper worth a measured trial, with hooks off. It is not a sandbox. Check the published checksum before running it. |
| rtk-ai/rtk | The same command-compression job as fastsh, aimed at Claude. Do not run both. Two compressors can hide the line that shows a pass or a fail. Try fastsh first. |
| ECC, 100x, the full superpowers set, unprompted, nonhuman, Omega, Graphify, Atlas, microsoft/FreeHand | Not added as extra always-on context. ECC and superpowers stay the optional integrations already listed. Load one when a task needs it. A thinner context leaves more of the model for the work. FreeHand had no sandbox and no native Windows build. |

Star counts and licences were taken from GitHub on that date. They will go stale. Read the current licence before any install.

## Added after that review

`gws-workspace` is a global skill. The person signs in on their own machine. The skill stores no account and no path.

`impeccable` and `unslop` sit on the web-design shelf. Open one when that job matches. They are not loaded into every session. Unslop keeps its CC BY 4.0 credit. Impeccable is Apache-2.0.
