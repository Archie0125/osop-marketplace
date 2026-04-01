# OSOP Plugin Marketplace

Official plugin marketplace for [OSOP](https://github.com/Archie0125/osop-spec) (Open Standard Operating Protocol) tools in Claude Code.

## Add This Marketplace

In Claude Code, run:

```
/plugin marketplace add Archie0125/osop-marketplace
```

## Install Plugins

After adding the marketplace:

```
/plugin install osop-skill@osop
```

## Available Plugins

### osop-skill

**Session logging, HTML reports, risk review, and self-optimization for AI coding assistants.**

4 slash commands:
- `/osop:osop-log` — Record what you just did as .osop + .osoplog.yaml
- `/osop:osop-report` — Convert to standalone HTML report
- `/osop:osop-review` — Analyze workflow for security risks (score 0-100)
- `/osop:osop-optimize` — Improve workflow from execution history

Source: https://github.com/Archie0125/osop-skill

## What is OSOP?

OSOP is the OpenAPI of workflows — an open standard for defining, validating, and executing SOPs and automation pipelines as portable YAML. Every AI action gets recorded as structured data that can be replayed, risk-analyzed, and improved over time.

- Spec: https://github.com/Archie0125/osop-spec
- Visual Editor: https://osop-editor.vercel.app
- MCP Server: https://github.com/Archie0125/osop-mcp
