# better-ade

**ADE: verified, not vibed.** AI agents do the work; it counts as done only when the tests pass.
Website: [ade.ardata.tech](https://ade.ardata.tech/).

Where it fits: [ade](https://github.com/better-ade/ade-cli) is the command, [ade-brain](https://github.com/better-ade/ade-brain)
the hub, [ade-method](https://github.com/better-ade/ade-method) the rules, [ade-skills](https://github.com/better-ade/ade-skills)
the skills, [ade-secrets](https://github.com/better-ade/ade-secrets) the keys, [ade-terminal](https://github.com/better-ade/ade-terminal)
the desktop app, and [ade-computer](https://github.com/better-ade/ade-computer) an isolated Ubuntu desktop with ADE installed.

## Start

```bash
curl -fsSL https://raw.githubusercontent.com/better-ade/ade-cli/main/install.sh | bash   # ade, the tagged release
ade setup                                                                                  # the guide, one step at a time
```

`ade setup` installs Claude Code, signs you in to Claude and GitHub, makes your hub from ade-brain, and starts a guided
first session; Telegram is optional. In a project of your own, without a hub: `ade init`.

## The stack

```mermaid
flowchart TB
  subgraph where["Where you work"]
    direction TB
    term["ade-terminal<br/>desktop app"]
    comp["ade-computer<br/>isolated desktop"]
  end
  cli["ade-cli<br/>the ade command"]
  subgraph work["What it sets up"]
    direction LR
    hub["Your hub, from ade-brain<br/>orchestrator and memory"]
    proj["Your projects<br/>your own repos"]
    hub -->|"agents"| proj
  end
  subgraph parts["What the agents load"]
    direction TB
    method["ade-method<br/>rules and core roles"]
    reg["ade-agent-registry<br/>specialist agents"]
    skills["ade-skills<br/>plugins"]
  end

  where --> cli --> work --> parts
```

Alongside, each usable on its own: [ade-secrets](https://github.com/better-ade/ade-secrets), a local key store; and
[ade-drill](https://github.com/better-ade/ade-drill), which runs every repo's checks at main each night.

## The repos

| Repo | What it is | Release |
|---|---|---|
| [ade-cli](https://github.com/better-ade/ade-cli) | The `ade` command: set-up, the workspace of tabs, hub and project commands, updates | 0.2.25 |
| [ade-brain](https://github.com/better-ade/ade-brain) | The hub template: the orchestrator, memory, journal, Telegram and the `bin/` scripts | 1.6.0 |
| [ade-method](https://github.com/better-ade/ade-method) | The rules every agent works by, the four core roles and the BMAD v6 settings | 2.4.0 |
| [ade-agent-registry](https://github.com/better-ade/ade-agent-registry) | Specialist agents, each loaded only when a task needs one | 1.1.0 |
| [ade-skills](https://github.com/better-ade/ade-skills) | A Claude Code plugin marketplace: git, browser, notes, trackers, the guard | 0.14.0 |
| [ade-secrets](https://github.com/better-ade/ade-secrets) | A local key store and terminal vault that refuses to run inside an agent session | 0.4.0 |
| [ade-terminal](https://github.com/better-ade/ade-terminal) | The ADE desktop app for macOS and Linux | 0.47.0 |
| [ade-computer](https://github.com/better-ade/ade-computer) | An isolated Ubuntu desktop in Docker with ADE installed | 0.1.12 |
| [ade-browser-extension](https://github.com/better-ade/ade-browser-extension) | ADE Browser: a Chrome and Brave extension that lets an ADE agent use a tab you share | 0.2.0 |
| [ade-mcp](https://github.com/better-ade/ade-mcp) | An MCP server for ADE, planned: no code yet | |
| [ade-drill](https://github.com/better-ade/ade-drill) | Nightly drills: every suite at main, cross-repo checks, the golden path | 0.1.0 |
| [ade-website](https://github.com/better-ade/ade-website) | The website | |
| [.github](https://github.com/better-ade/.github) | Shared CI and release workflows, and the PR and commit templates | |
