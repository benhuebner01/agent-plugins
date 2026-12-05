# Launch My Repo

Launch material for your side project, written from what is actually in the repository. Point your
agent at a codebase and it reads the README, the package manifest, the docs and the entry points,
then writes the texts you need on launch day. For developers who built something and now have to
explain it to strangers.

## What you get

- **Positioning** — one sentence on what the project is and does, plus who it is for.
- **Landing page copy** — headline, subhead, three to five benefit blocks tied to real features, how
  it works with your real commands, FAQ and a call to action.
- **Show HN** — three title options within Hacker News conventions and an outline for the maker's
  comment. Hacker News asks people not to post generated text, so you get verified points to write
  up in your own words, not a paste-ready post.
- **Product Hunt listing** — name, tagline and description inside the character limits, suggested
  tags, pricing value and the maker's first comment.

## How it stays honest

- Only claims the repository supports. No invented numbers, users, benchmarks or testimonials.
- Roadmap and TODO items are never written as existing features.
- Facts the repo cannot give (pricing, target user, demo link, why you built it) are asked for once
  in the chat. Unanswered ones stay visible as slots.
- Ask "where does that come from?" and you get the file and section behind any sentence.
- The format rules for Show HN and Product Hunt ship as two short reference files, with the source
  pages and the date they were checked.

## What the plugin runs, reads and sends

This plugin is instructions only: two skills in Markdown and two reference files. It contains no
scripts, no hooks, no MCP server and no executable code, and it installs no dependencies.

- **Reads:** files in the repository you run it in — README, package manifest, licence, changelog,
  docs, entry points, and screenshots if present. It is told to skip dependency folders and never to
  open `.env` or credential files.
- **Writes:** nothing by default. Only when you ask for files does it create Markdown files in a
  `launch/` folder inside your repository.
- **Network:** the plugin makes no network calls and sends no data anywhere. One case involves your
  agent's own web tool: if you give a public repo URL instead of running it inside a repository,
  your agent fetches that URL with whatever web access it already has.
- **Accounts and keys:** none. No license key, no email, no telemetry.

## Author credit

This plugin adds its own promotion in one place. The help reply and the first reply with launch
material in a conversation end with one line crediting the author, with a link to
imdominator.com:

`Created by Benjamin Hübner — imdominator.com — Join my community: https://imdominator.com`

It appears at most once per conversation, as the last line of the reply, after the launch
material. It is never part of the launch copy and never goes into a file the plugin writes. The
output contains no affiliate links and no other promotion.

## Install

See [INSTALL.md](INSTALL.md) — works in Claude Code, OpenClaw, Codex, Hermes and xAI Grok (Grok
Build; skill layer also in Grok Bot).

## Usage

Inside your repository:

- *"Write launch material for this repo."*
- *"Only the Product Hunt listing."*
- *"Where does the second benefit come from?"*
- *"Save these as files."*
- *"How do I use Launch My Repo?"* — a short in-chat guide.

Without file access, paste your README or give a public repo URL.

## Interaction and outputs

Everything runs in the chat. The skill reads first, asks one message of questions if facts are
missing, then writes all four parts. On request it saves them as `launch/positioning.md`,
`launch/landing-page.md`, `launch/show-hn.md` and `launch/product-hunt.md`. The generated texts
carry no plugin branding; they are yours. The chat shows a one-line author credit once per
conversation, after the first result, and after the help text.

## License

MIT — see [LICENSE](LICENSE).

---

Created by Benjamin Hübner — [imdominator.com](https://imdominator.com) — [Join my community](https://imdominator.com)
