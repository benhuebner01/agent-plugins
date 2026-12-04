# Privacy Policy — launch-my-repo

Effective: 2026-12-04

launch-my-repo is a plugin made of instructions only: Markdown skill files and reference files. It
contains no scripts, no hooks, no MCP server and no executable code. It has no server of its own,
so its author receives no data from you at any time.

## What the plugin handles

- **Reads:** files in the repository you run it in — README, package manifest, licence, changelog,
  docs, entry points, and screenshots if present. It is told to skip dependency folders and never
  to open `.env` or credential files.
- **Writes:** nothing by default. Only when you ask for files does it create Markdown files in a
  `launch/` folder inside your repository.
- **Network:** the plugin makes no network calls. If you give a public repository URL instead of
  running it inside a repository, your agent fetches that URL with its own web tool.
- **Collects:** nothing. No telemetry, no analytics, no email address, no license key, no account.

## Your AI provider

The plugin runs inside your AI agent (for example Claude Code). The repository content the agent
reads is processed by that agent and its model provider under their own privacy terms, the same as
any other file you open in the agent.

## Changes and contact

Changes to this policy are made in this file; its history is visible in the repository.
Questions: https://github.com/benhuebner01/agent-plugins/issues
