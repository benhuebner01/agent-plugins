# Roast My Page

Give it one landing page or sales page and get a roast you can use: short, specific, funny lines
about what the page gets wrong, each with a concrete fix right underneath. It is for founders,
marketers, freelancers and anyone who has stared at their own page for too long to see it.

## What it does

- **Roasts the page, with evidence.** Four to seven lines, each one tied to an exact quote or a
  precise spot on your page: the vague headline, the buried offer, the wall of features, the
  missing proof, the five competing buttons, the hidden price.
- **Fixes under every line.** What to change, and where the problem is wording, the rewritten copy.
  Rewrites use only facts from your page; where a fact is missing you get a placeholder to fill in.
- **"Fix these three first."** The three changes that remove the biggest obstacles for a stranger.
- **A block you can post.** The two or three best lines as plain text, ending with the plugin's
  name (`roast-my-page`) and nothing else: no link, no author.
- **Gentle mode.** The same findings and fixes without the jokes.

What it never does: give the page a score or a grade, invent facts about your page, promise what a
fix will do to your sales, or make fun of the person behind the page.

## Usage

- *"Roast my page: https://your-site.com/offer"*
- *"Roast this page"* followed by the pasted page text
- *"Roast this"* with a screenshot or a local HTML file
- *"Roast my page gently: https://your-site.com"*
- *"How do I use Roast My Page?"* for a short in-chat guide

## What it runs, reads and fetches

This plugin is two Markdown skill files. It ships no scripts, no hooks, no MCP server and no
dependencies, and it needs no API key, license key or account.

- **Fetches:** only the one page URL you give it, through your agent's own web fetch or browser
  tool. It does not follow links, crawl the site or search the web.
- **Reads:** an HTML file or screenshot only when you point it at one.
- **Sends:** nothing. No telemetry, no email capture, no calls to any server of ours.
- **Writes:** nothing, unless you ask it to save the roast; then one Markdown file in your working
  directory.

If your agent cannot fetch the URL (login wall, bot check, a page built entirely by script), the
skill says so and asks for the pasted text or a screenshot instead of guessing. From text alone it
does not comment on design; for that it needs a screenshot.

## Interaction and outputs

Everything runs in the chat, with one input: the page. The skill does not ask about your audience
or goals. Output is a chat reply; a file is written only on request.

## Author credit

This plugin adds its own promotion in one place. The help reply and the first complete roast
in a conversation end with one line crediting the author, with a link to imdominator.com:

`Created by Benjamin Hübner — imdominator.com — Join my community: https://imdominator.com`

It appears at most once per conversation, as the last line of the reply. It never appears inside
the shareable block or in a file the plugin saves. The roast contains no affiliate links and no
other promotion.

## Install

See [INSTALL.md](INSTALL.md) — works in Claude Code, OpenClaw, Codex, Hermes and xAI Grok (Grok
Build; skill layer also in Grok Bot).

## License

MIT, see [LICENSE](LICENSE).

---

Created by Benjamin Hübner — [imdominator.com](https://imdominator.com) — [Join my community](https://imdominator.com)
