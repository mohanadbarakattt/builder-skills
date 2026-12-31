<h1 align="center">Builder skills</h1>

<p align="center"><b>Small skills and prompts for people who build with AI: test its work, publish safely, and keep your site honest.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Is this AI good enough to use? Test it properly.&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/builder-skills
```

Then ask your AI:

> Is this AI good enough to use? Test it properly.

Free, [MIT](LICENSE), no account.

## Before and after

Made-up test of 20 answers.

| Before | After |
|---|---|
| The AI did a great job | Pass mark, set first: 15 of 20<br>Judges did not know which was AI<br>14 of 20 usable. Failed, by one |

## What is inside

Each one was written after it was needed on a real project. Use one, or all of them.

| Skill | When |
|---|---|
| `ai-shots` | Use to write prompts that turn a photo into a moving shot, or to plan b-roll, for any AI video tool the person already uses. |
| `benchmark-ai-work` | Use to find out if an AI, a prompt or an automatic feature is good enough to use or sell. Sets the pass mark first, compares against a simple baseline, runs a blind vote and reports the misses. |
| `desktop-eyes` | Use when you need to see the Windows screen or click through an app that has no API, CLI or MCP. Needs the AI Pet Creator app running. |
| `publish-repo-safely` | Use before making a private project public or pushing it to a new public repo. Finds secrets, personal data and missing licence files, including in old commits. |
| `sync-site-with-products` | Use when a company or portfolio site may be out of date with the products it lists, or after a product changes what it does, its price or its domain. |
| `video-formats` | Use when someone wants a video but has no structure yet. Picks a short format, such as a list, myth and fact, tutorial, story or before and after, and turns it into a shot list. |

**Prompts** to paste into any AI: [plain copy](prompts/plain-copy.md), [score stream clips](prompts/score-stream-clips.md), [site audit](prompts/site-audit.md).

**Needs:** Nothing extra.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/builder-skills`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/builder-skills
/plugin install builder-skills@builder-skills
```

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- They are separate tools, not one system.
- `desktop-eyes` lets an AI see your screen. Read it before you turn it on.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/builder-skills/issues) and say what you asked and what came back.


Like this? Tip $5 in crypto: https://nowpayments.io/payment/?iid=5335075414
