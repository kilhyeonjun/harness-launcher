# harness-launcher

[![CI](https://github.com/kilhyeonjun/harness-launcher/actions/workflows/ci.yml/badge.svg)](https://github.com/kilhyeonjun/harness-launcher/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kilhyeonjun/harness-launcher)](https://github.com/kilhyeonjun/harness-launcher/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**Check which project Codex will use before you start a session.** Register a directory once, then run `harness-auto --explain codex` from anywhere inside it. The launcher shows the selected profile and root without starting an agent.

On macOS, use the same project shortcuts for Codex CLI, Claude Code and Kiro CLI. A native Codex launch gets project-specific settings, tools and history. Your native login stays shared.

![Terminal replay: personal selects demo_personal, platform selects demo_platform, and the unregistered parent is refused.](docs/profile-routing.gif)

## Install

Start with macOS, Zsh, Git, Python 3.11+ and [Homebrew](https://brew.sh/). Install once with Homebrew; standalone source installation is disabled.

```zsh
brew tap kilhyeonjun/tap
brew install harness-launcher
```

## Try two projects in a minute

The [public demo](https://github.com/kilhyeonjun/harness-launcher-demo) needs no Codex account, API key or shell startup changes. Registration runs `config/launcher.env` as shell code. Review the [personal](https://github.com/kilhyeonjun/harness-launcher-demo/blob/main/profiles/personal/config/launcher.env) and [platform](https://github.com/kilhyeonjun/harness-launcher-demo/blob/main/profiles/platform/config/launcher.env) examples before running them.

```zsh
git clone https://github.com/kilhyeonjun/harness-launcher-demo.git
cd harness-launcher-demo
python3 scripts/try_profiles.py
```

The script registers both profiles in a temporary home and runs the same command in three directories. Look for `demo_personal`, then `demo_platform`. The final **no registered harness contains the current directory** message is expected: neither profile owns the parent. The script checks all three results and removes its temporary registrations.

## When is this useful?

| Question | Native Codex with the default home | Codex through harness-launcher |
| --- | --- | --- |
| What does changing directories select? | Working directory and applicable project configuration | The most specific registered root when using `harness-auto` |
| Where does local history live? | In the same user home unless you change `CODEX_HOME` | In a managed Codex home scoped to the project or isolated session |
| Which MCP tools are configured? | User and applicable project settings | Project definitions, local overlays and explicitly imported global servers |
| Does this switch accounts? | No | No — native sign-in is shared |

If you only need different coding instructions, native project settings may be enough. If you routinely switch tool sets or histories, see [Two projects, one Codex login](docs/two-projects.md). The launcher is **not** an OS sandbox.

## Quick start

Follow [Register a project](docs/launcher-reference.md#register-a-project) to create a trusted Git project with an initial commit and run `harness-profile register`. A Zsh function alone does not populate the registry. With the default paths, check the selection before starting an agent:

```zsh
export PATH="$HOME/.local/bin:$PATH"
cd "$HOME/work-harness"
harness-auto --explain codex
```

## Commands

For the example `wh` profile, choose one command below. Agent sessions require the corresponding CLI and its own authentication. With an `origin` remote, the Git isolation path uses `origin/main`, not your uncommitted changes. See [isolated sessions](docs/launcher-reference.md#isolated-sessions).

```zsh
wh                       # interactive workspace and runtime picker
wh --isolated codex base # start native Codex in an isolated session
wh --isolated claude base # start Claude Code in an isolated session
```

Registered source checkouts are for manual work, not direct Codex, Claude or OMP agent execution. [Read the boundary and exceptions](docs/terminal-runtimes.md#canonical-checkout-agent-boundary) before using other runtimes. Keep generated homes and local overrides out of Git with the [ignore template](templates/project.gitignore).

## Explore and contribute

- [Commands and presets](docs/launcher-reference.md#commands) · [Codex integration](docs/codex-integration.md) · [MCP and skills](docs/codex-surface.md)
- [Terminal runtimes](docs/terminal-runtimes.md) · [Orca](docs/orca-integration.md) · [herdr web UI](docs/herdr-web-ui.md)
- [Troubleshooting](docs/troubleshooting.md) · [All guides](docs/README.md) · [Changelog](CHANGELOG.md)
- [First contribution](CONTRIBUTING.md#first-contribution) · [Report a bug](https://github.com/kilhyeonjun/harness-launcher/issues/new/choose) · [Report a security problem privately](SECURITY.md)

[MIT license](LICENSE) · [Code of conduct](CODE_OF_CONDUCT.md)
