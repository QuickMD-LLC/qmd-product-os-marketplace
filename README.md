# qmd-product-os-marketplace

Claude Code marketplace pointer for the [`qmd-product-os`](https://github.com/QuickMD-LLC/qmd-product-os) plugin.

This repo contains a single file — `.claude-plugin/marketplace.json` — that tells Claude Code where to fetch the plugin. The plugin source itself lives in [`QuickMD-LLC/qmd-product-os`](https://github.com/QuickMD-LLC/qmd-product-os).

## Install (for QuickMD PMs)

In any Claude Code session:

```
/plugin marketplace add QuickMD-LLC/qmd-product-os-marketplace
/plugin install qmd-product-os@qmd-product-os-marketplace
```

That's it. Claude Code will clone the plugin into `~/.claude/plugins/cache/qmd-product-os-marketplace/qmd-product-os/<version>/` and load its skills the next time you open a session.

## Updating

```
/plugin marketplace update qmd-product-os-marketplace
/plugin install qmd-product-os@qmd-product-os-marketplace
```

## Why a separate repo

Mirrors the pattern used by [`qmd-design-marketplace`](https://github.com/ee-qmd/qmd-design): the marketplace pointer is decoupled from the plugin so the plugin repo stays clean and the marketplace can list multiple plugins later if the team wants to.
