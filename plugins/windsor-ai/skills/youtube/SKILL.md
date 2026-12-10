---
name: youtube
description: "YouTube channel, playlist and video analytics and channel management through Windsor.ai: views, watch time, average view duration and percentage, subscribers gained and lost, likes, comments, shares, traffic sources and search terms, audience retention, devices, countries, viewer age and gender, and Shorts compared with regular videos; it can also reply to and moderate comments, update a video's title, description, tags, category and privacy status, and add videos to or remove them from playlists, always after the user confirms the exact change. Use for questions about the user's own YouTube channel. Do not use for YouTube Ads, which run through Google Ads."
---

# YouTube via Windsor.ai

The connector id is `youtube`. It covers the user's own YouTube channels through the YouTube Analytics and Data APIs. It reads analytics and comments, and manages the channel: comment replies and moderation, video details and playlists. It has no ad or cost data; YouTube Ads run through Google Ads (`google_ads`), a separate connector.

Write actions today are `reply_to_comment`, `moderate_comment`, `delete_comment`, `update_video_details`, `add_video_to_playlist` and `remove_video_from_playlist`. The live set and each action's parameters are whatever `list_actions` returns. Thumbnails, captions and channel settings cannot be changed here; say so if asked.

## Reading
1. Call `get_connectors` to pick the channel; ask if several are connected.
2. Call `get_fields` for `youtube` and use the exact ids it returns. If the analysis needs segmentation controls, call `get_options`.
3. Call `get_data` with the fields, the channel and a date range.

Fields that are easy to misread:
- `views` without the `video` field is the channel total, which keeps views of videos deleted since; per-video rows (`video` field) exclude deleted videos, so they can sum to less than the channel total.
- `subscribers_gained` and `subscribers_lost` are attributed to the videos in the report. For the channel-wide daily series, which also counts subscriptions not made on a video, use `subscribers_gained_channel` and `subscribers_lost_channel`; these come from a separate channel report and cannot be requested together with `views`, `estimated_minutes_watched` or other video metrics, so read them in their own call. The current total is `subscriber_count`.
- `video_view_count` is a video's lifetime views, not views in the range; use `views` with the `video` field for the range.
- `creator_content_type` separates Shorts (`shorts`) from regular videos (`videoOnDemand`), live streams and stories.

Common reads:
- Channel trend: `date` plus `views` and `estimated_minutes_watched`, then a second call with `date` plus `subscribers_gained_channel` and `subscribers_lost_channel`.
- Top videos: `video`, `video_title`, `videourl` plus the ranking metric (for example `views` or `estimated_minutes_watched`).
- Shorts against regular videos: `creator_content_type` plus `views`, `average_view_percentage`.
- Traffic sources: `traffic_source` plus `views`.
- Search terms and referring sites: the traffic source with its detail field (search terms, external sites) plus `views`.
- Audience retention: one video (filter on its id) with the retention fields (elapsed video time ratio, audience watch ratio, relative retention performance) to find where viewers stop watching.
- Devices, countries, subscribers: device type, operating system, playback location, country or subscribed status plus `views` and watch time.
- Comments: the comment fields (text, author, date, likes, reply count) for the videos asked about.

## Managing the channel
1. Read what the change applies to with `get_data`: the video (id, title, description, tags, privacy status), the comment (id, text, author, video) or the playlist (id, title).
2. Call `list_actions` for `youtube` and read the schema of the action.
3. Show the exact change (which video, comment or playlist, the old value and the new value) and wait for an explicit yes. One change per confirmation unless the user approved an explicit list.
4. Call `execute_action` once and report the result from the tool.

Rules by action:
- **Video details:** send only what changes. Tags replace the whole list, so show the full new list, including the tags that stay. A privacy change to public or private takes effect at once; say so in the confirmation.
- **Replies:** show the exact text and the comment it answers. Replies are public and posted as the channel.
- **Moderation:** holding a comment for review hides it until a moderator acts; rejecting removes it with its replies and cannot be reversed; banning the author is a separate choice the user must ask for. Prefer holding over rejecting unless the user asks to reject. Comments the channel posted itself cannot be moderated.
- **Deleting:** only the channel's own comments and replies can be deleted, and it is permanent. To remove someone else's comment, reject it.
- **Playlists:** adding a video the playlist already holds changes nothing; removing takes out every entry of that video. The video itself stays.
- Each change uses part of the channel's daily YouTube API quota (50 units per change). For a long list, say how many changes will run before starting.

Reading comments and every write action need the channel management permission that Google shows when the user connects YouTube. If a call answers that the connection has read-only access, give the user the reconnect link from that message or from `get_connector_authorization_url` and ask them to keep every permission ticked. Analytics work without it.

## Reference real data
On an error (unknown field or channel), call the relevant discovery tool and retry with correct values, or report the specific error. Never invent view counts, subscriber numbers, watch time, video or comment ids. If a write result is uncertain (for example a timeout on a reply), say it may or may not have been posted and check before retrying.