# AIContol

<p align="center"><em>F&#42;ck off, <strong>All in contol</strong>.</em></p>

[![GitHub stars](https://img.shields.io/github/stars/locateam/aicontol?style=flat&labelColor=000000&color=6AA6DA&cacheSeconds=300)](https://github.com/locateam/aicontol/stargazers)
[![skills.sh installs](https://skills.sh/b/locateam/aicontol)](https://www.skills.sh/locateam/aicontol/aicontol)
[![Version: 2.0.0](https://img.shields.io/badge/version-2.0.0-DBE3E9?style=flat&labelColor=000000)](SKILL.md)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-FBFBF8?style=flat&labelColor=000000)](LICENSE)

English · [Русский](README.ru.md)

AIContol is a skill for building software with an AI agent while you review the work. The agent researches, proposes, writes code and runs checks. You decide what to build, edit the artifacts and approve each next step.

Version 2.0.0. See the [validation report](evals/REPORT.md) for static checks and behavioral trials on disposable projects.

## Install

With [Node.js](https://nodejs.org/) 22.20 or later and Git available, run:

```sh
npx skills add locateam/aicontol
```

The [Skills CLI](https://skills.sh/docs) lets you choose an agent and installs into the current project. To install globally for Codex:

```sh
npx skills add locateam/aicontol --skill aicontol --global --agent codex
```

The display name is AIContol; the technical skill name is `aicontol`.

To inspect the skills in a local checkout before installing:

```sh
npx skills add . --list
```

For a manual installation, copy the complete package into your agent's skills directory as `aicontol/`. Keep `SKILL.md` and its supporting directories together. Reload skill discovery if your agent requires it.

## Use

Select AIContol in your agent, or ask:

> Use $aicontol for this project. Start with the working agreement. I want to review each module myself.

The agent first agrees the process, allowed actions, language and review size with you. Installing the skill does not authorize it to begin project work.

## How the work moves

1. **MVP.** Agree on how to work, define the problem, choose the architecture, consolidate documentation, define module contracts, test risky assumptions, implement in increments and verify the core journey. These are the original eight steps.
2. **Iteration and stabilization.** Prioritize a defect or improvement, agree on what success looks like, make a small change, check the affected behavior and review the result. Repeat as needed, including after release.
3. **Pre-release verification.** Reserved for a future workflow covering security, failures and recovery, performance, accessibility and release readiness. Run relevant project checks during MVP and iteration too.

## Adopt or resume a project

> Use $aicontol on this existing project. Inspect it and propose which phase and work item we should start with.

The agent reads the relevant code, docs and evidence, then presents its proposed starting point and asks for your approval. Once confirmed, it records the phase, current work, evidence and next action in `AICONTOL_STATE.md` at the project root, or in your existing status file if you agree to reuse it.

> Save an AIContol checkpoint. I want to continue this in another agent.

Install AIContol in the receiving agent. Open the same project in the new environment, or copy the checkout with the checkpoint and any local files the work depends on. Then ask:

> Use $aicontol and continue from the project state. Tell me what you found and wait for confirmation.

The new agent compares the checkpoint with the current workspace, summarizes what is done and pending, and asks you to confirm the next action. You can also choose a different task and return to the suspended one later. See [adoption and handoff](references/CONTINUITY.md) for how the state is recovered.

## Change the plan

The agent proposes `PIPELINE OVERRIDE:` as the default phrase. Once you accept it, you can give a scoped instruction:

> PIPELINE OVERRIDE: skip the feasibility prototype for M03 and start its approved implementation.

The agent records what was skipped and the missing evidence. You can always say "stop" or change the process in plain language. The phrase is a convenience, not a password.

This skill is a working agreement, not a security sandbox. It cannot guarantee compliance or override host permissions. Publishing, deployment, spending and external data transfers need their own applicable authorization. Other helper skills can be used within the agreement; conflicting workflow rules need a scoped decision.

## Package contents

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | Activation, approvals, overrides and continuity |
| [Style](style/STYLE.md) | Communication and review packets |
| [Pipeline](references/PIPELINE.md) | Stage contracts and checkpoints |
| [Verification](references/VERIFICATION.md) | How to check changes in behavior, interfaces and UI |
| [Tool policy](references/TOOL_POLICY.md) | Helper skills, MCP tools and exceptions |
| [Project state](assets/PROJECT_STATE.md) | Resumable state, decisions and permissions |
| [Module contract](assets/MODULE.md) | Interfaces, risks and acceptance cases |
| [Stage review](assets/STAGE_REVIEW.md) | Review template |
| [Evaluation scenarios](evals/SCENARIOS.md) | Behavioral cases to run in a disposable workspace |
| [Validation report](evals/REPORT.md) | Checks actually run and remaining gaps |
| [Sources](SOURCES.md) | Influences and deliberate differences |
| [Agent metadata](agents/openai.yaml) | Optional Codex UI metadata |

The instructions are in English. You choose the conversation and project documentation language. No particular framework, MCP server or subagent runtime is required.

## Make it installable from GitHub

Publish the complete package at `locateam/aicontol`, with `SKILL.md` at the repository root. Keep its `name: aicontol`, description and referenced files in the published revision. The repository must be accessible to whoever installs it; a public repository is the simplest option for public distribution.

No npm package or `package.json` is needed: `npx` runs the Skills CLI, which downloads the skill from GitHub. After publishing, check discovery:

```sh
npx skills add locateam/aicontol --list
```

Then try the installation command above. According to the [Skills FAQ](https://skills.sh/docs/faq), listing on skills.sh follows installations recorded through CLI telemetry. Adding a badge alone does not register a skill or create an install count.

## Contributing

Keep workflow changes in the entrypoint and references, communication changes in the style file, and reusable artifacts in templates. Validate frontmatter and local links, then run relevant [behavioral scenarios](evals/SCENARIOS.md) in a disposable workspace. Record the host/model, input, observed actions and outcome. A static validator cannot prove the agent will respect a checkpoint.

The README wording was reviewed using [Humanizer](https://github.com/blader/humanizer) as an editorial reference. It is not a runtime dependency.

## License

[GNU Affero General Public License v3.0 only](LICENSE) (`AGPL-3.0-only`).
