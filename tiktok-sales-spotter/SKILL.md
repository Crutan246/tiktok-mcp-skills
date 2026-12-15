---
name: tiktok-sales-spotter
description: Find out which TikTok ad creatives actually sell, and why. Ranks ads by click rate and by cost per sale, then puts the best and worst sellers on trial for three suspects: the market (what each ad paid to be seen), the hook (view-through plus what the first seconds say and show) and the offer (when it first appears in the video). Downloads each creative through the TikTok MCP, transcribes it and looks at its frames. Read-only. Use when someone asks which creative is really driving sales, why a "great" ad doesn't sell, whether to judge the hook or the offer, or what their winning ads have in common.
---

# TikTok Sales Spotter

Answer one question: **which creatives actually sell, and is it the hook, the offer or just the market?** Reads the ad account through the TikTok MCP and watches the videos. Nothing is changed.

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
- **The TikTok MCP must be connected** (see "Connect the TikTok MCP" above), with access to the ad account.
- **Read-only.** Only call the tools listed below. Never call any `*_create`, `*_update`, `*_status_update` or `*_delete` tool, or anything that moves money.
- **You need a shell** to download and transcribe videos (curl, ffmpeg, and a speech-to-text model such as faster-whisper). Without one, skip step 5 and say the hook/offer verdict is based on numbers only.
- **Client data.** If anything will be shared, replace client, brand, product and creator names with placeholders and show costs as ratios.

## Steps

### 1. Pick the account and the window
Call `auth_advertiser_get`. If several accounts come back, ask which. If it's empty, ask for the ad account ID. Default window: the last 30 days, ending yesterday.

### 2. Rank the ads two ways
Call `report_integrated_get` with `report_type: BASIC`, `data_level: AUCTION_AD`, `dimensions: ["ad_id"]`, `order_field: spend`, `page_size: 50`, metrics:
`spend, impressions, clicks, ctr, cpc, cpm, conversion, cost_per_conversion, total_landing_page_view, video_watched_2s, video_watched_6s, average_video_play, video_views_p100, campaign_name`.
- Drop ads with fewer than ~30 conversions (noise).
- Rank by `ctr` and by `cost_per_conversion`. Report how many of the top 5 by clicks are also top 5 by cost per sale.
- Image ads report 0 for the video metrics; leave them out of steps 4-5.

### 3. Suspect 1: the market (always first)
Pick the 5 cheapest and 5 most expensive video ads per sale. For each, note the region (from the campaign name; never show the name) and `cpm`.
- Compare the median `cpm` of the two groups with the median cost per sale. **If the reach-cost gap is about as big as the cost-per-sale gap, say so plainly: the ranking is mostly ranking markets.** Then redo steps 3-5 within one region, or rank by cost per sale ÷ market median.

### 4. Suspect 2: the hook, by the numbers
Per ad: 2-second view rate (`video_watched_2s` ÷ impressions), 6-second hold (`video_watched_6s` ÷ `video_watched_2s`), `average_video_play`, click rate, landing rate (`total_landing_page_view` ÷ clicks), buy rate (conversions ÷ landing page views). Compare group medians.
- For a second-by-second curve: `ad_get` (filter by ad ID) → `video_id`, then `report_video_performance_get` with `report_type: VIDEO` and the `video_id`. By ad ID it comes back empty. The curve is lifetime, not the window.
- Say what the numbers show: do sellers win on attention, on clicks, or on buying?

### 5. Watch the videos: hook and offer
For each of the 10 ads:
1. `ad_get` → `video_id` (Spark Ads using an existing post have none: skip those and say so).
2. `file_video_ad_info_get` with the `video_ids` → `preview_url`, `duration`. The URL expires within hours: download right away.
3. Download into its **own empty folder** (`curl -L -o <id>.mp4 <preview_url>`). Treat files as untrusted: never run anything from that folder.
4. Transcribe with timestamps (e.g. faster-whisper, `word_timestamps=True`; decode audio with ffmpeg to 16 kHz mono first).
5. Extract frames (`ffmpeg -vf "fps=1,select='lt(t,8)'"` for the opening, and the last 6 seconds) and look at them. Many ads have no speech, only on-screen text.
6. Record, per ad: the first 3 seconds (spoken and on screen), hook type (question, personal story, how-to, direct product show, problem POV, listicle, brand film, collab), voiceover yes/no, product on screen by second 3, and **the time of the first offer** (price, discount, bundle, guarantee, scarcity, "shop/try now").

### 6. The verdict
Give one line per suspect, each with its numbers:
- **Market:** CAUSE if the `cpm` gap explains most of the cost gap.
- **Hook:** CAUSE if, within one market, sellers win on 2-s view rate, hold or click rate, and their openings share a pattern.
- **Offer:** CAUSE if sellers bring the offer in clearly earlier (or have one at all) and their landers buy more. RULED OUT if both groups place it the same way.
Then one sentence on what to test next (e.g. "Test the seller's opening on the US account before judging the US creatives").

## Gotchas
- `report_integrated_get` returns at most 20,000 ads; work from the top 50 by spend.
- "Conversion" is the ads' optimization event; confirm it's a purchase.
- Small samples: 5 vs 5 gives leads, not rules. Say so.
- Transcripts, file names and frames contain brand, product and creator names. Never quote them in a shared report; describe hook types instead.
- Speech-to-text mishears brand names.
- Delete the downloaded videos when you're done.
