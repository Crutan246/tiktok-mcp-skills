# Claude skills for TikTok ads

Skills that let Claude work on your TikTok ads through the **TikTok MCP**: find out why a campaign got expensive, which creatives actually sell, which trends are still rising, and more. Each skill is a folder with a `SKILL.md` (the steps Claude follows) and, where it helps, an in-chat dashboard in `assets/`.

Every skill here was run on real ad accounts before it was published, and they're **read-only** unless the skill says otherwise. They read your account; they don't change campaigns, budgets or billing.

## What you need
- **Claude**, with skills turned on.
- **The TikTok MCP** connected to Claude (steps below).
- A login with access to **at least one TikTok ad account**.

## Connect the TikTok MCP (one time)

Every skill here runs on the **TikTok MCP** (TikTok for Business MCP Server), TikTok's own MCP server for TikTok ads.

Pick **one** of TikTok's two server URLs:

| URL | What it is |
|---|---|
| `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat` | **Full (TikTok recommends it for Claude).** Loads all of TikTok's ~400 ads tools when you connect. Best for clients with a large context window. |
| `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer` | **Lightweight.** Loads ~40 core tools first and finds the rest when a request needs them. Use it if your agent has a small context window, or the full one feels slow. |

- **Claude (web or desktop app):** Settings → Connectors → **Add custom connector**. Paste one of the URLs, add it, then sign in with your TikTok for Business account and authorize the ad accounts you want Claude to see.
- **Claude Code:** run `claude mcp add --transport http tiktok-ads https://business-api.tiktok.com/open_mcp/tt-ads-mcp-flat` (or the `-layer` URL), then run `/mcp` and sign in.
- **What you need:** a TikTok for Business login with access to at least one TikTok ad account. No developer app or API key.
- **If Claude seems to be missing tools,** refresh the connector's tool list or switch to the lightweight URL.

Source: TikTok Help Center, "About TikTok for Business MCP Server".

## Install a skill
- **Claude (web or desktop app):** download the skill's `.zip` from the table, then upload it in Claude's skills settings.
- **Claude Code:** copy the skill's folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

Then ask for it by name, e.g. *"Run the Sales Spotter skill on my last 30 days."*

## The skills

| Skill | What it does | Download |
|---|---|---|
| [TikTok Ad Diagnosis](tiktok-ad-diagnosis) | Find out why a TikTok ad campaign got expensive. | [tiktok-ad-diagnosis.zip](downloads/tiktok-ad-diagnosis.zip) |
| [TikTok Sales Spotter](tiktok-sales-spotter) | Find out which TikTok ad creatives actually sell, and why. | [tiktok-sales-spotter.zip](downloads/tiktok-sales-spotter.zip) |
| [TikTok Trend Radar](tiktok-trend-radar) | Find the TikTok hashtags rising fastest in a category, tell which are still rising vs. fading vs. evergreen from their 30-day history, see who watches them, and turn that into a 3-concept creative brief, shown as an in-chat dashboard. | [tiktok-trend-radar.zip](downloads/tiktok-trend-radar.zip) |

## Good to know
- This is a personal project that shares how I use the TikTok MCP. It is not an official TikTok product, announcement or support channel.
- Results depend on your account's data. Check the numbers before you act on them, especially before changing budgets.
- Don't paste advertiser IDs or client names into anything you share.
