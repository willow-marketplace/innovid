---
name: google-ads
description: Analyze and manage Google Ads through Windsor.ai. Use when the user asks about their Google Ads performance, such as pulling campaign, ad group, or keyword metrics (cost, impressions, clicks, conversions, CPA, ROAS), comparing date ranges, or finding top or underperforming campaigns, or when they want to pause or enable campaigns, ad groups or ads, change budgets, bids, bidding strategies or portfolio bidding strategies, edit responsive search ads or Performance Max asset groups, upload image assets, set tracking templates or final URL suffixes (UTM parameters), change network and location settings, add keywords or negative keywords, set targeting, or create campaigns (Search, Display or Performance Max), ad groups, asset groups and responsive search ads. Do not use for other ad platforms (Meta/Facebook, TikTok, LinkedIn, Microsoft Ads), organic social, or GA4/website analytics.
---

# Google Ads via Windsor.ai

Windsor.ai exposes Google Ads data (read) and a broad set of campaign
management actions (write) through MCP tools. The connector id is `google_ads`. Pass `google_ads` as the connector on every tool call; the Windsor.ai server
serves all connectors, so it is never implied.

Golden rules:

- **Never guess field, account, action, or option names.** They come from
  `get_fields`, `get_connectors`, `list_actions`, and `get_options`. Call those
  first; do not invent identifiers.
- **Reads are safe; writes change real ad spend.** Only call `execute_action`
  after the user has confirmed the specific change.
- Report numbers the user asked for, concisely. Don't dump raw rows unless asked.

## 1. Check what is connected

Call `get_connectors` to see which Google Ads accounts are connected (each has
an id and, usually, a name). If none are connected, help the user connect one:
call `get_connector_authorization_url` (or `get_connector_connect_info` for the
auth type and steps) and give them the setup link; do not describe manual
dashboard navigation.

If the user names an account, match it to a connected account id. If several are
connected and the request is ambiguous, ask which account.

## 2. Reading performance data

1. Call `get_fields` for `google_ads` to get valid field ids (e.g. campaign,
   ad_group, date, cost/spend, impressions, clicks, conversions, conversion
   value. Use the exact ids returned, not these examples).
2. If the analysis needs attribution windows or other segmentation controls, call
   `get_options` to see the connector's options and valid values.
3. Call `get_data` with:
   - `fields`: the ids you actually need (keep the set small).
   - `accounts`: the target account id(s); omit for all connected accounts.
   - A date range: either `date_from`/`date_to` (`"2026-02-01"`), or
     `date_preset`: `last_7d`, `last_30d`, `last_Xd`/`last_Xw`/`last_Xm`,
     `this_month`, `this_year`, `last_year`. Append `T` to include today
     (e.g. `last_7dT`, `this_monthT`); `T` works on `last_Xd`, `this_month`,
     `this_year` and `last_year`, not on `last_Xw` or `last_Xm`.
   - `options`: only if get_options showed relevant ones.
   - `filters`: optional conditions, e.g. `[["cost", "gt", 100]]`; combine with
     `"and"`/`"or"` and nest as needed.

Common requests → recipe:

- **Overview / trend:** fields `date` + the metrics, over a preset range.
- **By campaign:** fields `campaign` + metrics; sort/aggregate in your answer.
- **Best / worst campaign:** pull campaign + the metric, then rank; return only
  what was asked (e.g. just the campaign name) if the user constrained the
  output format.
- **Efficiency:** cost per conversion = cost ÷ conversions; ROAS = conversion
  value ÷ cost. Compute from returned fields; note if conversions are zero.

Watch out: most Google Ads money fields (spend, cost, `budget_amount`) are in
the account currency (state it if known); fields ending in `_micros`, and
`recommended_budget_amount`, `keyword_average_cpc` and `top_of_page_bid_*`,
are in micros. Check the field description. Conversions can be fractional. If a field the user wants isn't in
`get_fields`, say so rather than substituting a different metric.

## 3. Managing campaigns (write actions)

Google Ads exposes a broad set of write actions via `list_actions` /
`execute_action`. Always call `list_actions` first for the exact ids and JSON
schemas, and treat the summary below as a guide. They cover:

- **Create / structure:** `create_campaign` (Search or Display, with a daily
  budget; created paused), `create_ad_group`, `create_ad_asset`,
  `rename_campaign`, `rename_ad_group`, `update_ad_group`,
  `create_responsive_search_ad`
  (3 to 15 headlines, 2 to 4 descriptions, a final URL; created paused).
- **Edit a responsive search ad:** `update_responsive_search_ad` changes the
  headlines, descriptions, final URL or display path of an existing ad in place;
  the ad keeps its id and its performance data. `headlines` and `descriptions`
  replace the whole list, so read the current assets first and send every one
  the user wants to keep, not only the changed ones.
- **Performance Max:** `create_performance_max_campaign` creates the campaign
  in one request, with its daily budget, its bidding (`maximize_conversions`
  with an optional target CPA, or `maximize_conversion_value` with an optional
  target ROAS), its business name and logos, and its first asset group.
  `create_asset_group` adds another asset group to an existing Performance Max
  campaign. An asset group needs 3 to 15 headlines (30 characters), 1 to 5
  long headlines (90), 2 to 5 descriptions (90), a final URL, at least one
  landscape image (1.91:1) and one square image (1:1); the campaign also needs
  a business name (25 characters) and a square logo. Images and logos are
  existing image assets of the account, passed by the asset id that the Google
  Ads asset library shows, or the ids that `upload_image_asset` returns.
  These actions cannot design images, so ask the user for the images or the
  asset ids and never invent them or the ad copy. The
  campaign is created paused; an asset group added later is created enabled
  and serves as soon as the campaign does, so say that when you confirm.
  Performance Max campaigns have no ad groups or keywords, so
  `create_ad_group`, `create_responsive_search_ad` and the keyword actions do
  not apply to them. To change an existing asset group, `update_asset_group`
  sets its name, final URLs (the list is replaced) or status, and
  `update_asset_group_assets` adds and removes headlines, long headlines,
  descriptions, images, logos and YouTube videos in one request (to replace
  an asset, add the new one and remove the old one). The group must keep the
  minimums above. Enabling an asset group starts spend when its campaign is
  enabled; say so in the confirmation. Both results name the previous
  values, which undo the change. Retail Performance Max with a Merchant Center feed,
  audience signals and search themes are not available.
- **Image assets:** `upload_image_asset` uploads one or more JPEG or PNG
  files (up to 5120 KB each) to the account's asset library and returns one
  `asset_id` per image, in the order sent. It has `requires_files`, so it runs
  through `upload_files`; in an IDE no widget appears, so run the one-time
  `curl` command it returns with the user's file paths. Uploading links
  nothing: pass the `asset_id` to `create_ad_asset` (asset_type `image`), or
  as an image asset id of `create_asset_group`,
  `create_performance_max_campaign` or `update_asset_group_assets`. The same
  image uploaded again returns the existing `asset_id`.
- **Status:** `pause_campaign` / `enable_campaign`, `pause_ad_group` /
  `enable_ad_group`, `pause_ad` / `enable_ad`.
- **Keywords:** `push_keywords` (add positive keywords to an ad group; they are created
  paused by default),
  `update_keywords`, `remove_keywords`, `push_negative_keywords` and
  `remove_negative_keywords` (campaign- or ad-group-level).
- **Targeting and schedule:** `set_campaign_geo_targeting`,
  `set_campaign_language_targeting`, `set_ad_schedule`.
- **Network and location settings:** `update_campaign_settings` turns Google
  Search, Search Partners (`target_search_network`, which needs Google Search
  on) and the Display Network on or off, and sets how people are matched to
  targeted and excluded locations (`PRESENCE_OR_INTEREST` or `PRESENCE`). It
  applies to Search, Display and Shopping campaigns, not Performance Max.
  These settings change where the campaign spends from the moment they
  apply, so show the current and the new setting. The result names the previous values, which undo the change.
  The locations themselves are set with `set_campaign_geo_targeting`.
- **Budget & bidding:** `set_campaign_budget` (`daily` or `lifetime`, with
  `apply_to_shared_budget` for shared budgets), `set_campaign_bidding_strategy`
  (manual CPC, target CPA/ROAS, maximize conversions/clicks, …),
  `set_target_cpa`, `set_target_roas`, `set_cpc_bid_ceiling`, `set_max_cpc`.
- **Portfolio bidding strategies:** `create_portfolio_bidding_strategy`
  (target CPA, target ROAS, or maximize clicks, with optional CPC bid limits),
  `update_portfolio_bidding_strategy` (targets and bid limits; the type cannot
  change) and `set_campaign_portfolio_bidding_strategy` (attach a campaign,
  which replaces its current bidding strategy). A portfolio strategy is shared:
  a change to it changes the bidding of every campaign attached to it, so name
  those campaigns in the confirmation. Read them with `get_data` and the
  `bidding_strategy_*` fields. To detach a campaign, set a standard strategy
  with `set_campaign_bidding_strategy`.
- **Tracking:** `set_url_options` sets or clears the final URL suffix and the
  tracking template of one campaign, ad group or ad (for example UTM
  parameters). Google uses the most specific level. A change on an ad sends the
  ad to Google's review again; say so before confirming. The result shows the
  previous values, which undo the change.
- **Customer Match audiences:** `create_customer_match_list`,
  `upload_customer_match_list` (async; poll `get_customer_match_upload_status`),
  `rename_customer_match_list`, `delete_customer_match_list`, and
  `attach_user_list_to_ad_group` / `detach_user_list_from_ad_group`. Upload
  members as raw email/phone/address; the action hashes them; matching runs in
  the background and the list isn't targetable until it completes.
- **Ad assets (sitelinks, callouts, structured snippets, calls, images):**
  `list_ad_assets` lists assets and their links at account, campaign or ad-group
  level; `link_ad_asset` links an existing asset to the account, a campaign or
  an ad group (and undoes `remove_ad_asset`); `update_ad_asset` edits a shared
  asset everywhere it is linked; `pause_ad_asset` / `enable_ad_asset` pause or
  enable a link without changing the asset; `remove_ad_asset` removes the link
  at one level and leaves the asset and its other links intact. Find ids with
  `list_ad_assets` and use the `level` the schema asks for.
- **Offline conversions:** `upload_offline_conversions` uploads offline (click)
  conversions to an 'Import from clicks' conversion action, matching by click id
  (gclid/gbraid/wbraid) and/or raw email, phone or address, which the action
  hashes. It is asynchronous: poll `get_offline_conversion_upload_status` with
  the returned `request_id` after 30 minutes, then at most every 15 minutes.
  Set `order_id` so repeat uploads do not double-count, and confirm the
  conversion action id and values before uploading.

Budget mechanics:

- Budgets, bids, bid limits and target CPA in write actions are in
  **micros** (their parameter names end in `_micros`): 1,000,000 micros = 1
  unit of the account currency, so `50000000` = 50.00. Convert the user's
  amount to micros. Target ROAS, here and in portfolio strategies, is a ratio
  instead (`4.0` means 400%). Reported
  fields such as `spend`, `cost`, `cpc` and `cost_per_conversion` are already
  in currency units; only fields whose id ends in `_micros` are micros.
- `set_campaign_budget` / targets set an **absolute** value, not a delta. To
  "raise by 20%", read the current value first, compute the new absolute
  amount, and set that.
- `create_campaign`, `create_ad_group` and `create_responsive_search_ad`
  produce **paused** items by default, so nothing serves until the user enables
  it. A new Performance Max campaign is created paused as well. `create_ad_asset` has no status, so the asset can start serving once
  created (call and sitelink assets after Google's review).

Write workflow, every time:

1. Resolve the campaign to its `campaign_id` (via a `get_data` read on
   `campaign` + id fields if the user gave a name).
2. Build the exact params from the `list_actions` schema.
3. **Show the user the concrete change and ask them to confirm**; e.g.
   "Pause campaign 'Summer Sale' (id 123…) on account 456…?" or "Set daily
   budget for campaign X to €50.00 (50000000 micros)?".
4. Only after an explicit yes, call `execute_action` and report the result.

If the user says "pause the worst campaign", first do the read + ranking, then
name the specific campaign and confirm before pausing; don't pause based on the totals alone.

## 4. Reference the user's data, don't fabricate

If a tool returns an error (unknown field/connector/account), call the relevant
discovery tool (`get_fields`, `get_connectors`, `list_actions`) and retry with
correct ids. Never fill gaps with made-up numbers or campaign names.