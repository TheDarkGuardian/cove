# Cove

> Ajanları paralel çalıştırmak için tasarlanmış masaüstü IDE. Sohbet, terminal, worktree ve uzak makine tek pencerede.

A desktop IDE built around one idea: you run several agents at once, and the IDE should be the place where their work lands. Bring your own Claude Code or Codex, your own local or remote machines, your own tools. Cove does not ship a model and does not lock you to one agent.

## Features

**Bots** — a bot takes a job, spawns workers in their own workspaces, links the pull request and comes back to you only when it needs a decision.

**Chat or terminal** — run any agent in a chat UI or as the raw CLI, and move a conversation between the two without losing context.

**Orchestrate agents** — hand a large task to one coordinator. It splits the work, starts worker agents in separate workspaces and collects their results.

**Run anywhere** — pair a remote server, work on any SSH host, or give a worktree its own cloud VM. Agents keep running when your laptop sleeps.

**Mobile** — pair with the mobile app to get pinged when an agent needs you, reply in chat, and keep work moving from anywhere.

**Review AI output** — review diffs, leave notes on exact changed lines, send focused feedback back to the agent.

**Git integration** — stage, commit, branch and open pull requests without leaving the workspace.

**Parallel worktrees** — every task gets its own worktree, so agents never fight over the same checkout.

**Design mode** — inspect and adjust UI while the agent is still iterating.

**GitHub and Linear, native** — issues, pull requests and tickets are first-class, not a webview.

**CLI** — script the same workflows the UI runs.

**Plugins** — extend the app with declarative plugins, panels, themes and syntax grammars.

**Split anything** — chats, terminals, diffs and editors in arbitrary splits.

## Build

Requires Node and pnpm.

```bash
pnpm install
pnpm dev            # run in development
```

Platform builds:

```bash
pnpm build:win      # Windows
pnpm build:mac      # macOS
pnpm build:linux    # Linux
```

`pnpm build` runs the full desktop pipeline (typecheck, CLI, renderer, web and mobile bundles). Native addons are rebuilt by `postinstall`; use `pnpm rebuild:electron` or `pnpm ensure:electron-runtime` if a runtime switch leaves them stale.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/main/` | Electron main process, agents, SSH, persistence |
| `src/renderer/` | React UI, workspace layout, panels |
| `src/packages/` | Workspace packages (process host and shared libs) |
| `src/shared/` | Code shared between main and renderer |
| `native/` | Native helpers (terminal host, sidecar, platform shims) |
| `mobile/` | Mobile app |
| `cloud/` | Cloud workspace services |
| `config/` | Build, static analysis and release scripts |
| `examples/plugins/` | Plugin examples |
| `docs/` | Documentation |

## License

MIT © 2026 TheDarkGuardian. See [LICENSE](LICENSE).
