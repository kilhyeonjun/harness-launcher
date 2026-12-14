# Two projects, one Codex login

Suppose you maintain a documentation site and a release tool. You want the site’s reference search in one project and the release tracker in the other. You do not want to edit one global configuration every time you change terminals.

## Check the directory first

Try the [public walkthrough](../README.md#try-two-projects-in-a-minute). The recording replays its terminal output, with pauses added for readability. It shows profile selection, not a model response.

To inspect the raw decision yourself, start in a trusted clone of the [demo](https://github.com/kilhyeonjun/harness-launcher-demo). Review both `config/launcher.env` files first: registration executes shell code. The following Zsh block puts the registry and command links under a temporary directory. It prints the directory so you can remove it afterwards.

```zsh
(
  set -e
  scratch=$(mktemp -d)
  echo "Temporary registration directory: $scratch"
  export HARNESS_PROFILE_HOME="$scratch/registry"
  export HARNESS_PROFILE_BIN_DIR="$scratch/bin"
  harness-profile register "$PWD/profiles/personal"
  harness-profile register "$PWD/profiles/platform"
  (cd profiles/personal && harness-auto --explain codex)
  (cd profiles/platform/config && harness-auto --explain codex)
)
```

In the second JSON record, `profile` is `demo_platform`, `harness_root` ends in `profiles/platform`, and `work_root` ends in `profiles/platform/config`. The last two paths differ because the current directory is **inside** the registered root. The [resolver](../bin/harness_profile_resolver.py) chooses the deepest unique registered ancestor, not a name inferred from a Git remote.

If neither root owns the directory, `harness-auto` stops. An explicitly named shortcut behaves differently: outside its own root it can default to that registered root. Check the directory rather than assuming those two entry points are interchangeable.

## Decide what should differ

| Boundary | Documentation site | Release tool |
| --- | --- | --- |
| Registration | A trusted Git checkout with prefix `site` | A different trusted checkout with prefix `release_tools` |
| Project MCP definitions | Search for public reference material | Look up release tickets |
| Local session history | Resume a discussion about broken links | Resume a changelog review |
| Native login | The active Codex account | The same account |

These are example policies, not servers bundled with the demo. In each checkout, maintain shared definitions in `.mcp.json`. Local overrides can **add** servers via `.mcp.local.json` or `mcp.local.json`; duplicate names are rejected rather than silently replaced. Keep local files out of version control. If a global server is needed, [opt it in explicitly](codex-integration.md#mcp-translation). A [surface manifest](codex-surface.md) can narrow the set further.

## Choose a runtime without changing the project

After [registering your own projects](launcher-reference.md#register-a-project), use the shortcut menu to select a workspace and agent. For example, use native Codex in one isolated session to check links and Claude Code in another to review the patch. A separate runtime does not inherit the first agent's conversation: share a commit or a diff, not a session ID. Native Kiro uses `kiro-cli`; `kiro` instead selects a Claude gateway. Kiro and gateway launches do not offer the same [checkout isolation](terminal-runtimes.md#canonical-checkout-agent-boundary).

Before doing real work, check three things:

1. **Route:** compare the selected root and current directory with `--explain`. That command exits before runtime preparation.
2. **Tools:** in a fresh session, inspect the available MCP servers. Verify both the expected server and the absence of the other project's server. Do not share generated config or credentials in an issue.
3. **History:** check the intended project's [resume options](codex-integration.md#session-commands). A project-scoped home is not a promise of a blank history on each invocation. Isolated sessions can also have their own runtime roots.

The generated home is output, not a configuration source. Its [authentication link](codex-integration.md#auth-behavior) can point at the same native login across projects. If the two projects must not have access to each other, use separate credentials and an appropriate operating-system boundary. A different directory or command prefix is not access control.
