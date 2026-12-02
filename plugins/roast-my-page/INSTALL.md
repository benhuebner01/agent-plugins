# Install: Roast My Page

This one package works in **Claude Code, OpenClaw, OpenAI Codex, Hermes and
xAI Grok** — all manifest formats ship side by side, your platform picks up
its own. Grok Build can load the complete plugin; Grok Bot can use the packaged
skill layer when the plugin/private skill is available in its Marketplace.

Unzip first (if you got this as a zip). Keep the folder anywhere permanent,
e.g. `~/agent-plugins/roast-my-page/`.

## Claude Code

```
/plugin marketplace add <path-to-this-folder>
/plugin install roast-my-page@roast-my-page-local
```

Or from the main marketplace repo:

```
/plugin marketplace add benhuebner01/agent-plugins
/plugin install roast-my-page@imdominator-agent-plugins
```

## OpenClaw

OpenClaw loads the Claude Code plugin layout directly:

```
openclaw plugins install <path-to-this-folder>
```

## OpenAI Codex

Add the unzipped folder as a local marketplace, then install from `/plugins`
and start a new session:

```
codex plugin marketplace add <path-to-this-folder>
codex
/plugins
```

Manual skill-only fallback: copy the skills into your global skills folder:

```
cp -r <this-folder>/skills/* ~/.agents/skills/
```

(Windows PowerShell: `Copy-Item -Recurse <this-folder>\skills\* $HOME\.agents\skills\`)

Then invoke with `$roast-my-page` or let Codex trigger it implicitly.

## Hermes

This package follows the Agent Plugins v1.0.0 layout (root `plugin.json`),
which Hermes installs natively:

```
hermes plugins install <path-to-this-folder>
hermes plugins enable roast-my-page
```

(Plugins install disabled by default — the `enable` step is required.)

## xAI Grok Build

Grok reads both the native `.grok-plugin/` files and the Claude Code layout:

```
grok plugin install <path-to-this-folder> --trust
grok plugin enable roast-my-page
grok inspect
```

Or use the main marketplace repository:

```
grok plugin marketplace add benhuebner01/agent-plugins
grok plugin install roast-my-page --trust
grok plugin enable roast-my-page
```

Only install trusted plugin sources. `--trust` activates the plugin's skills,
hooks and MCP servers.

## Grok Bot

Open `Settings → Plugins`. Install the published plugin or packaged skill from
`Marketplace`; private skills appear under `Yours` and must be enabled for the
current Bot. If this package has not been published to a Grok Bot-accessible
Marketplace yet, use its `skills/roast-my-page/SKILL.md` as a private skill.

## Setup

None. No API key, no license key, no account. Type *"Roast my page: <URL>"* or ask
*"How do I use Roast My Page?"*.

---

Created by Benjamin Hübner — [imdominator.com](https://imdominator.com) — [Join my community](https://imdominator.com)
