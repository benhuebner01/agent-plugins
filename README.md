# Agent Plugins

Small, free, single-purpose plugins for AI coding agents. Each one does one job, needs no API key
and no account. Every plugin ships manifests for Claude Code, OpenAI Codex, Grok Build, OpenClaw
and Hermes; so far they are tested in Claude Code.

## Plugins

| Plugin | What it does |
|---|---|
| [launch-my-repo](plugins/launch-my-repo) | Reads your code repository and writes launch material from what is actually in it: positioning line, landing page copy, Show HN titles and outline, Product Hunt listing. |
| [roast-my-page](plugins/roast-my-page) | Roasts a landing or sales page with sharp, specific lines and puts a concrete fix under each one. |

Each plugin folder has its own `README.md` (what it reads, sends and fetches) and `INSTALL.md`
(steps for all five platforms).

## Install in Claude Code

```
/plugin marketplace add benhuebner01/agent-plugins
/plugin install launch-my-repo@imdominator-agent-plugins
/plugin install roast-my-page@imdominator-agent-plugins
```

After installing, type `launch-my-repo-help` or `roast-my-page-help` to see what the plugin needs
from you and one example to try.

## What these plugins do not do

No telemetry, no license check, no email capture, no network calls of their own. A plugin only
fetches a page when you give it a URL, through your agent's own web tool. Details are in each
plugin's README.

## License

MIT, see [LICENSE](LICENSE). Each plugin folder carries the same license file.

## Author

Benjamin Hübner, [imdominator.com](https://imdominator.com). Issues and suggestions are welcome
in this repository's issue tracker.
