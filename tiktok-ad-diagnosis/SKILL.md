---
name: tiktok-ad-diagnosis
description: Find out why a TikTok ad campaign got expensive. Ranks every campaign by cost per conversion, compares the problem campaign day by day against a healthy one in the same region, rules causes in or out (clicks, landing page, fatigue, auction), and ends with a one-page diagnosis report you can send a client. Uses the TikTok MCP, read-only. Use when someone asks why their TikTok ads are dying, why CPA went up, what's wrong with a campaign, or for a client-ready performance diagnosis.
---

# TikTok Ad Diagnosis

Answer one question: **why did this campaign get expensive, and what should I fix first?** Reads the ad account through the TikTok MCP. Nothing is changed.

## Before you start
- **The TikTok MCP must be connected**, with access to the ad account you want to diagnose.
- **Read-only.** Only call the tools listed below. Never call any `*_create`, `*_update`, `*_status_update` or `*_delete` tool, or anything that moves money, in this skill. If the user asks you to apply a fix, stop and tell them to do it themselves or confirm each change separately, outside this skill.
- **Client data.** If the report will be shared, replace client names, IDs and spend with placeholders ("Client A") and show costs as ratios (e.g. 3.9×) unless the user says otherwise.

## Steps

### 1. Pick the account and the window
Call `auth_advertiser_get`. If there are several accounts, ask which one. Default window: the last 30 days, ending yesterday.

### 2. Rank every campaign
Call `report_integrated_get` with `report_type: BASIC`, `data_level: AUCTION_CAMPAIGN`, `dimensions: ["campaign_id"]`, metrics `campaign_name, spend, impressions, ctr, conversion, cost_per_conversion`, `order_field: spend`, `page_size: 20`.
- Skip campaigns with no conversions or tiny spend (under ~5% of the top campaign).
- **Compare like with like.** Group by region and goal (campaign names often say it, e.g. US vs. EU, promo vs. always-on). Costs differ a lot between regions, so never compare a US campaign to an EU one.
- Flag the **problem campaign**: high spend and the highest cost per conversion in its group. Pick the **healthy benchmark**: the cheapest campaign with real volume in the same group. Tell the user both and the ratio ("3.9× more per conversion").

### 3. Go day by day, side by side
Call `report_integrated_get` again with `dimensions: ["campaign_id", "stat_time_day"]` (max 30 days per call), filtered to the two campaigns (`filtering: [{"field_name":"campaign_ids","filter_type":"IN","filter_value":"[\"<id1>\",\"<id2>\"]"}]`), metrics `spend, impressions, ctr, cpm, frequency, conversion, conversion_rate, cost_per_conversion`.
- Drop days with $0 spend, and days with fewer than ~10 conversions (one-day noise, e.g. a 157× spike on 3 conversions).
- Find the turn: the first day and the last day of the run, how much cost per conversion moved, and any date that matters (Black Friday, a launch, a creative swap).

### 4. Rule things in and out
Compare the problem campaign with the benchmark over the same days:

| Check | Metric | Reads as the cause when… |
|---|---|---|
| **Clicks / creative** | `ctr` | much lower than the benchmark (e.g. under half) |
| **Landing page / offer** | `conversion_rate` (of clicks) | lower than the benchmark. If it's higher, people who click buy: rule it out |
| **Fatigue** | `frequency` (per day) | high (about 3+ a day) or climbing every day |
| **Auction / cost to reach** | `cpm` | it rose sharply while CTR and conversion rate held |

Label each one **CAUSE**, **RULED OUT** or **WATCH**, always with the numbers behind it. More than one can be a cause; rank them.

### 5. Optional: TikTok's own diagnosis
You can call `tool_diagnosis_get` (ad group suggestions) or `tiktok_ads_diagnosis_agent`. **Gotcha:** in testing, `tool_diagnosis_get` returned no suggestions and `tiktok_ads_diagnosis_agent` timed out after 60 s twice. Don't wait on them. Diagnose from the report data above and mention their result only if they return one.

### 6. Show the report
If you can make an artifact or render HTML in chat, open `assets/ad-diagnosis.html`, replace the `data` JSON with the real results (same shape), and show it. It has four parts: the ranking, the day-by-day chart, the rule-out bars and the diagnosis. If you can't render HTML, use markdown tables with the same four parts.

### 7. Say what to fix first
One sentence, tied to the top cause. Examples:
- Low CTR, good conversion rate → "Fix the creative: the hook isn't earning the click. Test 3 new openers before adding budget."
- Good CTR, low conversion rate → "Fix the landing page or the offer, not the ad."
- High frequency → "Refresh the creative or widen the audience."
- CPM spike only → "It's the auction. Hold budget until costs settle, or shift budget to cheaper days."

## Gotchas
- `stat_time_day` limits a report to 30 days; split longer windows.
- Names are metrics, not dimensions: request `campaign_name` in `metrics`.
- Filters are JSON arrays with the value as a JSON-array string (see step 3).
- Campaigns that stopped still show $0 days; drop them before averaging.
