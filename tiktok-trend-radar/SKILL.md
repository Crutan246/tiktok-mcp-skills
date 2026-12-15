---
name: tiktok-trend-radar
description: Find the TikTok hashtags rising fastest in a category, tell which are still rising vs. fading vs. evergreen from their 30-day history, see who watches them, and turn that into a 3-concept creative brief, shown as an in-chat dashboard. Uses the TikTok MCP, read-only. Use when someone asks what's trending on TikTok, what to post this week, trend research for ads or content, or a creative brief from TikTok trends.
---

# TikTok Trend Radar

Answer one question: **what in my category is rising right now, and is it worth jumping on?** Uses public trend data from the TikTok MCP. Nothing in the ad account is read or changed.

## Connect the TikTok MCP (one time)

This skill runs on the **TikTok MCP** (TikTok for Business MCP Server), TikTok's own MCP server for TikTok ads. If its tools aren't available in this chat, stop and show the user these steps before doing anything else.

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

## Before you start
- **The TikTok MCP must be connected** (see "Connect the TikTok MCP" above), and the user's login must have access to **at least one TikTok ad account**. The trend tools need an advertiser ID to authorize the call, even though the data is public. No ad account means no trend data; say so plainly and stop.
- **Read-only.** Only call the tools listed below. Never call any `*_create`, `*_update`, `*_status_update` or `*_delete` tool in this skill.

## Steps

### 1. Pick the account and the category
1. Call `auth_advertiser_get`. If it returns one account, use it. If several, ask which one (any works; it's only used to authorize). If none, stop and explain the requirement above.
2. Ask (or infer from the conversation) the **category**, **country** (default `US`) and **window** (default `7DAY`; options `1DAY`, `7DAY`, `30DAY`, `120DAY`). Map the user's words to a `category_name` value from the `discovery_trending_list` schema (e.g. "skincare" → `BEAUTY_AND_PERSONAL_CARE`, "restaurants" → `FOOD_AND_BEVERAGE`). Tell the user which category you picked.

### 2. Get the trending hashtags
Call `discovery_trending_list` with `discovery_type: HASHTAG` and the category, country and window.
- The response is **large** (200 hashtags with 30 days of history each, often ~500 KB). Don't repeat it back. If you can run code, parse it there; otherwise read only what you need.
- Pull out: the **top 10 by `rank_position`**, and the **5 biggest risers** by `rank_change` (a number; `NEW` means newly entered, so list those separately).
- **Flag brand hashtags** (a company or product name) so the user can decide whether to use them.

### 3. Pick 3–5 hashtags and get their details
You can run step 2 for more than one category and compare across them. Choose a mix: the biggest riser, one big steady tag, and one surprise (a NEW entry or an unexpected riser). For each, call `discovery_detail_get` with the **same** country and window (a different one returns an error). You get:
- `trending_history`: ~30 days of `views_daily` and `rank_position_daily` (rank can be null when it's outside the ranked list that day)
- `audience_insights.audience_ages`: share of viewers 18–24, 25–34, 35+
- `hashtag_status`: `ONLINE` means it can also be used for ad targeting

**Label each one from its 30-day `views_daily`.** Work out:
- growth = average of the last 7 days ÷ average of the first 7 days
- momentum = average of the last 3 days ÷ average of the 7 days before those
- dip = the lowest single day between the first and last 7 days

| Label | Rule | What it means for the user |
|---|---|---|
| **RISING** | growth ≥ 1.5 and momentum ≥ 1.1 | Still climbing. Act this week, before it peaks |
| **STEP UP** | growth ≥ 1.5 and momentum < 1.1 | Jumped to a new level and leveled off. Not urgent; treat it as the new normal |
| **SECOND WAVE** | dip ≤ 0.6 × first 7-day average and last 7-day average ≥ 1.4 × dip, growth < 1.5 | It came back. Short window; check momentum, since it may already be sliding |
| **FADING** | growth ≤ 0.67, and not SECOND WAVE | Probably too late for a trend push |
| **EVERGREEN** | anything else | Big and steady: use it for always-on content, not a trend push |

Also report `hashtag_status`: **ONLINE** means advertisers can target people who watch that hashtag; OFFLINE means they can't. `audience_ages` can come back empty; say "no age data" rather than guessing.

Always show the numbers behind the label (e.g. "4.4M → 17.4M views a day").

### 4. Get the top videos
Call `discovery_video_list` with the chosen `hashtag_ids` (up to 10), same country and window. It returns up to 20 videos per hashtag, ranked by views, comments, likes and shares.
- **It returns links only** (video ID, share URL, embed URL): no caption, sound or view count. Don't describe what's in the videos. Tell the user to watch the top 3–5 per hashtag for hooks, formats and sounds; that's the human step.

### 5. Optional: a caption hashtag set
Call `tool_hashtag_recommend_search` with 1–3 seed keywords (`operator: OR`). Results mix in other languages and markets (e.g. #skincarekenya); keep only the ones that fit the user's market.

### 6. Show the dashboard
If you can make an artifact or render HTML in chat, open `assets/trend-radar.html`, replace the sample `DATA` object with the real results (same shape), and show it as an HTML artifact. The template has the top 10, risers, a 30-day chart per pick with a hover tooltip, the audience age split, the top video links and the brief. If you can't render HTML, use markdown tables with the same sections.

### 7. Write the brief
Three concepts, one per pick (or the user's choice). For each:
- **Trend:** the hashtag and its label
- **Why now:** the numbers (rank change, views first7 → last7)
- **Who's watching:** the age split, and call it out when 35+ is a big share
- **Hook idea:** first 2 seconds, written for the user's product or brand
- **Caption:** 3–5 hashtags from step 5
- **Watch first:** 3 links from step 4

Only claim what the data shows. Formats and hooks are your suggestions, not something you saw in the videos.

## Tools used (all read-only)
`auth_advertiser_get` · `discovery_trending_list` · `discovery_detail_get` · `discovery_video_list` · `tool_hashtag_recommend_search`

## Gotchas
- No ad account on the login → error 40002 "The advertiser ID is required."
- `discovery_detail_get` and `discovery_video_list` must use the same country and window as the trending list.
- Trend data changes daily. Put the date on everything you show.
- Don't put advertiser IDs in anything the user might share.
