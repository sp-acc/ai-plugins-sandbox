# AI Plugins Sandbox Marketplace

A lightweight marketplace repository for AI plugins, designed as a small sandbox for experimenting with plugin manifests, skill definitions, and curated plugin listings.

This workspace demonstrates how a compact catalog of AI plugins can be organized, documented, and shared in a repo-friendly structure for marketplace discovery and experimentation.

## Overview

The repository currently includes one educational plugin:

- Animal in Latin — an educational skill that provides the scientific (Latin) name of animals, along with brief contextual descriptions and classification details.

## Marketplace Structure

```text
.
├── README.md
├── plugins/
│   └── animal/
│       ├── README.md
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── in-latin/
│               └── SKILL.md
├── .claude-plugin/
│   └── marketplace.json
└── .github/
    └── workflows/
        └── sync-version.yml
```

## Getting Started

This project is a small marketplace example that can be used from the Claude Code CLI.

### 1) Register the marketplace repo

```bash
claude plugin marketplace add sp-acc/ai-plugins-sandbox
```

### 2) Browse the marketplace

```bash
claude plugin list --available --json
```

Or run `/plugin` inside a Claude Code session and open the Discover tab.

### 3) Install the plugin

```bash
claude plugin install in-latin@sp-marketplace
```

After installing, you can inspect the plugin's components and token cost:

```bash
claude plugin details in-latin
```

### 4) Use the plugin

After installation, invoke the plugin through the slash command:

```text
/in-latin:in-latin tiger
```

The bare `/in-latin tiger` also works unless another skill or command has taken that name.

The skill will return:

- common name
- scientific name
- family information
- status (extant or extinct)
- brief educational description

## Notes

This repository is intentionally compact and easy to extend. New plugins can be added by creating a new folder under `plugins/` with a `.claude-plugin/plugin.json` manifest and skills under `skills/<name>/SKILL.md`.

Validate changes with:

```bash
claude plugin validate --strict .
```

---

This sample marketplace is meant to showcase a clean pattern for delivering educational AI plugins in a reproducible repository layout.
