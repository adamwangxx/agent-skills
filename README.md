# agent-skills

Reusable skills for coding agents.

## Skills

- [herdr-app-communication](skills/herdr-app-communication/SKILL.md) helps agents send tasks and results through Herdr Core (`hc`) in the Herdr desktop app. The [layout guide](skills/herdr-app-communication/references/app-layout.md) covers creating spaces, tabs, panes, and a second window.

## Install

Run this from the project where you want to use the skill with Codex.

```sh
npx skills add adamwangxx/agent-skills --skill herdr-app-communication --agent codex
```

Add `--global` to install it for all your projects. In Codex, invoke it with `$herdr-app-communication`.
