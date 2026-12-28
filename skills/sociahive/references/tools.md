# SociaHive tool catalog

Tools a normal paid or trial account can call over MCP. `scope` is the API key scope; one-click Connect keys and OAuth sign-in carry `agent:execute`, `accounts:read`, `posts:read`, `posts:write`, `flows:read`, `flows:write`, `analytics:read`, `templates:read`, `uploads:write`. Tools needing another scope work only with a custom API key (Settings, API keys).

Ids: `postId` is a scheduler post id; `flowId` a flow id; `accountId` the account's @handle or its `id` from `list_accounts`. Where a tool accepts `postName` or `flowName` (the caption's opening words, the flow's name), use it instead of looking an id up. Rate limits: read 120/min, write 30/min, expensive 5/min, 1,000/day.

## Session

| Tool | Purpose | Key args | Scope |
|---|---|---|---|
| `whoami` | Signed-in user, tier, plan limits. Call first. | none | none |
| `list_capabilities` | Tools this key can call. | none | none |
| `list_toolsets` | Tool groups this connection can load, their tools, and which are loaded. Listed only in connections that asked for groups (`?toolsets=a,b`). | none | none |
| `enable_toolset` | Load one tool group and return its tools. Its description lists the groups this account can load. Listed only with `list_toolsets`. | `name` | none |

Tool groups: `core`, `flows-advanced`, `scheduler-advanced`, `media`, `analytics`, `growth`, `agency`, `admin-bulk` (the delete tools). Every client gets all tools. `?toolsets=a,b` on the server URL or the `X-MCP-Toolsets: a,b` header starts a connection with `core` and those groups only; it loads others with `enable_toolset`. `?toolsets=all` gives every tool. A tool that is not listed can still be called by name.

## Accounts and media

| Tool | Purpose | Key args | Scope |
|---|---|---|---|
| `list_accounts` | Connected accounts with `id`, `platform`, `username`, `status` (`connected`, `needs_reauth`, ...). Use only when asked what is connected, or to resolve `ambiguous_reference`. | `platform`, `status` | accounts:read |
| `get_capabilities` | What each account can do (automation vs scheduling). | `accountId` | accounts:read |
| `list_published_media` | Posts and reels live on Instagram, newest first. Instagram only: posts sent through the scheduler to other platforms, YouTube and TikTok included, are in `list_scheduled_posts`. `mode`: `latest` (only the newest, "my latest reel"), `id` (one item by the platform's media id in `id`), `search` (captions by meaning, `query`). | `mode`, `id`, `query`, `mediaType`, `limit`, `accountId` | accounts:read |
| `upload_media_from_url` | Copy a JPEG, PNG, WebP, MP4 or MOV into SociaHive from a public URL, or in ChatGPT from a file in the conversation; returns `url`, `mediaType`. A PDF is accepted for a file in a flow message, never as post media. Asks for confirmation showing the whole URL; with an API key, `confirm: true` runs it in one call. 30 per hour. | `url` or `file` (ChatGPT), `confirm` | uploads:write |
| `request_media_upload` | Start direct uploads of files that have no public URL (on this computer, or in a private Google Drive): one file as `fileName`, `mimeType`, `sizeBytes` (exact), or up to 25 as `files`. Returns `uploadId`, `uploadUrl` for an HTTP `PUT` (valid 15 minutes) and `headers` per file; with `files`, `uploads` in input order plus `errors` (`index`, `reason`, `retriable`) for refused files and `status` `ok` or `partial`. Needs a client that can run code to send each file with its own `PUT` (`curl --upload-file FILE -H "Name: value" URL`). 200 uploads an hour. | `fileName`, `mimeType`, `sizeBytes` or `files` | uploads:write |
| `finalize_media_upload` | After the `PUT`, check the stored file and return its `url` and `mediaType`, like `upload_media_from_url`: one upload as `uploadId`, or up to 25 as `uploads` (`items` in input order, failed ones in `errors` with `retriable`). A file over the plan limit or not of the declared type is deleted. Adds it to the media library unless `addToMediaLibrary: false`. | `uploadId` or `uploads`, `fileName`, `addToMediaLibrary` | uploads:write |
| `list_account_destinations` | Channels, communities, blogs or lists inside one account (Telegram, Slack, Lemmy, Tumblr, Dev.to, Hashnode, WordPress, Listmonk, Dribbble). Pass the id as `metadata.destination_id` on that target; `input` checks one the user named. A platform without destinations (YouTube, for example) returns an empty list. | `accountId`, `input`, `fresh` | posts:read |
| `list_media` | The user's media library (earlier uploads), newest first. | `kind`, `tag`, `query`, `limit`, `cursor` | posts:read |
| `generate_post_image` | 1 to 4 AI images from a description or the caption. Studio, Pro and Agency; 5 AI credits per image. Too few credits fails with `credits_exhausted`: tell the user how many are needed, do not retry. | `prompt` or `caption`, `aspect`, `count` | uploads:write |
| `list_pinterest_boards` | Boards of each connected Pinterest account. A Pin is saved to a board: pass the chosen board's `id` as `metadata.boardId` on the Pinterest target. An account with one board needs no `boardId`. | `accountId` | posts:read |

`list_published_media` needs `accountId` (a @handle or id) when the user has several accounts.

## Posts and scheduling

| Tool | Purpose | Key args | Scope | Confirm |
|---|---|---|---|---|
| `create_scheduled_post` | New post. No `scheduledAt` = draft, with it = scheduled; `nextSlot: true` takes the next free posting slot. | `text`, `platforms[]` (`platform`, optional `accountId`, `contentType` `carousel`, per-target `text`, `media`, `metadata`, `article`, `detached`), `media[]` (`type`, `url`, `altText`, `coverUrl`, `coverTimeMs`), `scheduledAt` or `nextSlot`, `timezone`, `signatureId` | posts:write | no |
| `schedule_post` | Schedule an existing draft; can attach a comment automation (left off). | `postId` or `postName`, `scheduledAt`, `timezone`, `attach_automation` (one of `keyword`+`link`, `prompt`, `template_id`+`inputs`; optional `accountId`) | posts:write (+ flows:write when attaching) | no |
| `arm_post_automation` | Make the comment automation attached to a scheduled post go live with the post. Asks for confirmation. With an API key: `confirm: true` without `contentHash` returns the steps and a `contentHash`; after the user agrees, `confirm: true` with that `contentHash` arms it. A changed automation is refused. | `postId` or `postName`, `confirm`, `contentHash` | posts:write, flows:write | yes |
| `detach_post_automation` | Take the automation off a scheduled post. The post is unchanged and goes out as scheduled; an automation that is already live stays live. Asks for confirmation (the token two-step; `confirm: true` does not apply). | `postId` or `postName` | posts:write | yes |
| `update_scheduled_post` | Edit or reschedule a draft or scheduled post. Media replaces all. | `postId` or `postName`, `text`, `media`, `scheduledAt`, `timezone`, `signatureId`, `detachedPlatforms`, `articles` | posts:write | no |
| `duplicate_scheduled_post` | Copy a post as a new draft (text, media, channels, options, tags). | `postId` or `postName` | posts:write | no |
| `cancel_scheduled_post` | Scheduled to draft. Idempotent. | `postId` or `postName` | posts:write | no |
| `delete_scheduled_post`, `bulk_delete_scheduled_posts` | Delete one post, or up to 50 at once. AI apps: 50 deletes a day. | `postId` or `postName`; `postIds[]` | posts:write, agent:destructive | yes |
| `restore_scheduled_post` | Bring a deleted post back; one that was scheduled or waiting for approval comes back as a draft (`needsScheduling: true`). An attached automation is not restored. | `postId` or `postText` (words from its text) | posts:write | no |
| `bulk_reschedule_posts` | Move up to 50 posts; per-post failures are listed. | `postIds[]`, `scheduledAt`, `timezone` | posts:write | no |
| `publish_post_now` | Publish immediately. Irreversible. | `postId` or `postName` | posts:write | yes |
| `publish` | Same outcome as `publish_post_now`; prefer that one. | `postId`, `platforms` | posts:write | yes |
| `retry_failed_post_platforms` | Send again only the platforms that failed on a failed or partially published post; platforms where it was published stay as they are. Asks for confirmation (the token two-step). | `postId` or `postName`, `platforms` | posts:write | yes |
| `set_youtube_thumbnail` | Set a new custom thumbnail on the YouTube video or Short a post already published. Refused while YouTube is still processing the video, and for a post that is not live yet (use `yt_thumbnail_url` on the post). Up to 20 changes a day. | `postId` or `postName`, `thumbnailUrl` (https image URL) | posts:write | no |
| `list_youtube_videos` | Videos and Shorts on a connected YouTube channel, newest first, including ones SociaHive did not post. The next page with `pageToken`. | `accountId`, `limit` (up to 50), `pageToken` | posts:read | no |
| `update_youtube_video` | Edit a video of the channel; only the fields sent change. A video whose post is not published yet is edited through the post. Up to 30 edits a day. | `videoId` (id or link), `title`, `description`, `tags[]`, `categoryId`, `privacy`, `embeddable`, `license` | posts:write | no |
| `list_youtube_playlists` | The channel's playlists, up to 50. | `accountId` | posts:read | no |
| `add_to_youtube_playlist` | Add a video of the channel to a playlist by id or title; a title no playlist has creates it. Up to 50 a day. | `videoId`, `playlistId` or `playlistTitle`, `privacy` | posts:write | no |
| `list_youtube_comments` | Comments on the channel or one video, newest first, or the ones held for review. `own` marks the channel's own. | `videoId`, `status` (`published`, `held`), `limit` (up to 100), `pageToken` | posts:read | no |
| `moderate_youtube_comments` | Hold, publish, reject or delete up to 50 comments. A rejected comment cannot be published again; only the channel's own can be deleted. Up to 50 calls a day. | `commentIds[]`, `action` (`hold`, `publish`, `reject`, `delete`) | posts:write | yes |
| `set_youtube_captions` | Captions for a video from an .srt or .vtt link, up to 5 files a day per channel. Captions it already has in that language are kept unless `replace` is true. | `videoId`, `captionsUrl`, `language`, `name`, `replace` | posts:write | no |
| `list_facebook_posts` | Posts on a connected Facebook Page, newest first, including ones SociaHive did not publish. | `accountId`, `limit` (up to 100), `pageToken` | posts:read | no |
| `update_facebook_post` | Edit the text of a published post, or the text and title of a video or Reel. Facebook only allows it for posts made through SociaHive. Up to 50 a day. | `facebookPostId`, `text`, `title` | posts:write | no |
| `delete_facebook_post` | Delete a published post from the Page; it cannot be undone. Up to 50 a day. | `facebookPostId` | posts:write | yes |
| `list_facebook_comments` | Comments and replies on a post of the Page, hidden ones included. | `facebookPostId`, `limit`, `pageToken` | posts:read | no |
| `moderate_facebook_comments` | Hide, unhide or delete up to 25 comments; up to 200 a day. | `commentIds[]`, `action` (`hide`, `unhide`, `delete`) | posts:write | yes |
| `reply_to_facebook_comment` | A public reply under a comment, as the Page. Up to 50 a day. | `commentId`, `text` | posts:write | yes |
| `list_scheduled_posts` | Drafts, scheduled, published, failed. 20 per page unless `limit` (up to 100); the next page with `cursor`. | `status` (`draft`, `scheduled`, `published`, `failed`, `all`), `platform`, `limit`, `sortOrder`, `cursor` | posts:read | no |
| `get_scheduled_post` | One post with per-target status, error, live link, `contentType` and `options` (the platform options set on that target), and its automation. | `postId` | posts:read | no |
| `get_scheduler_calendar` | Posts in a date range, 200 max. | `fromDate`, `toDate` (ISO), `platform` | posts:read | no |
| `add_to_evergreen`, `list_evergreen` | Queue of recyclable captions that fills gaps in the calendar. | `text`, `sourcePostId` | posts:write / posts:read | no |
| `find_next_slot` | Next free posting slot for these accounts (next 60 days). Read only; holds nothing. | `accountIds`, `after` | posts:read | no |
| `list_posting_slots` | Weekly posting times per account. | `accountIds` | posts:read | no |
| `add_posting_slot`, `update_posting_slot`, `delete_posting_slot` | Add, change or delete a weekly posting time. | `slotId`, `accountIds`, `weekday`, `time`, `timezone` | posts:write | no |
| `list_signatures`, `create_signature` | Saved sign-offs appended when a post publishes; use the id as `signatureId` (`"none"` for no signature). | `name`, `text`, `accountIds`, `isDefault` | posts:read / posts:write | no |
| `list_rss_feeds`, `update_rss_feed` | RSS feeds (up to 5) and how each item becomes a post: draft, AI draft, or AI-written and scheduled into the next slot. Pause, resume or change mode, instructions, tone, accounts, daily cap. | `feedId`, `paused`, `mode`, `instructions`, `tone`, `accountIds` | posts:read / posts:write | no |
| `get_post_link_clicks` | Clicks on a post's short links. | `postId` | posts:read | no |
| `add_post_milestone_action`, `list_post_milestone_actions` | When a post reaches a number of likes, comments, reposts or views on an account, repost it (X) or add a comment (X, Instagram, Facebook), once. Paid plans. | `postId`, `accountId`, `metric`, `threshold`, `action`, `text` | posts:write / posts:read | yes (`add_post_milestone_action`) |
| `create_review_link`, `list_review_links` | Send a post to a client for approval; read what they said. Studio, Pro and Agency. | `postId` or `postName`, `reviewerName` | posts:write / posts:read | yes (`create_review_link`) |
| `create_client_invite`, `list_client_invites` | A link a client opens to connect their own accounts into one of the user's account groups. Studio, Pro and Agency. Needs `accounts:write` (a custom key, or an OAuth client that requests it). | `groupId` or `groupName`, `platforms`, `maxAccounts` | accounts:write / accounts:read | yes (`create_client_invite`) |

A tool the user's plan does not include fails with `feature_disabled`.

Platform options go in a target's `metadata` as strings:
- `li_document: "true"`: a LinkedIn post with 2 or more images goes out as one document (a swipeable PDF, one page per image).
- `li_document_title`: the title shown above that LinkedIn document, plain text up to 400 characters; without it the first line of the text is used.
- `yt_upload_now: "true"`: a YouTube video is uploaded right away as private and goes public at the scheduled time; editing or cancelling the post updates or deletes it on YouTube. Needs the YouTube account reconnected for the `youtube.force-ssl` permission.
- `yt_thumbnail_url`: an https image URL used as the custom thumbnail of a YouTube video or Short. On a post with `yt_upload_now` whose video is already on YouTube, it can be changed up to the scheduled time.
- `yt_playlist`: the title of a playlist the YouTube video is added to once it is published; a title no playlist has creates it.
- `yt_notify_subscribers: "false"`: subscribers get no notification for the YouTube video. `yt_embeddable: "false"`: other sites cannot embed it. `yt_license: "creativeCommon"`: Creative Commons in place of the standard license.
- `yt_captions_url` with `yt_captions_language` (default `en`): an https .srt or .vtt link added as captions once the YouTube video is published.
- `fb_cta_type` (`LEARN_MORE`, `SHOP_NOW`, `SIGN_UP`, `BOOK_TRAVEL`, `DOWNLOAD`, `CONTACT_US`) with `fb_cta_link` (https): a button on a Facebook post without photos or videos.
- `fb_target_countries`: two-letter codes separated by commas (`US,CA`, up to 25); only people there see the Facebook post or Reel.

A Facebook target takes `contentType: "reel"`: one vertical video, 3 to 90 seconds.

`scheduledAt` accepts ISO 8601 or `tomorrow 9am`, `friday 5pm`, `next monday`, `in 2 hours`, resolved in `timezone` (UTC if omitted).

## Analytics

| Tool | Purpose | Key args | Scope |
|---|---|---|---|
| `get_analytics_overview` | Totals, per-platform counts and a 30 day timeline. | `startDate`, `endDate` (YYYY-MM-DD), `platform` | posts:read |
| `get_post_analytics` | Impressions, reach, engagement, likes, comments, shares, saves, clicks for one published post, one row per target. An Instagram Reel's row adds `avgWatchTimeSeconds`, `totalWatchTimeSeconds` and `insights.reels_skip_rate` (share of plays skipped in the first 3 seconds). A YouTube video's row adds `avgWatchTimeSeconds`, `avgViewPercentage` and, in `insights`, `engaged_views`, `engaged_view_rate` (engaged views as a share of views), `subscribed_views`, `unsubscribed_views`, `subscribed_watch_minutes` and `unsubscribed_watch_minutes`; YouTube reports them 2 to 3 days after publishing. Rates are 0 to 100; each number appears once the platform reports it. | `postId` | posts:read |
| `get_content_insights` | Which formats, weekdays and pillars beat the account average, with sample sizes, plus top and bottom posts. | `weeks` (1 to 12) | analytics:read |
| `get_flow_stats` | Triggers, button clicks, unique users, status breakdown, 7 day timeline for one flow. | `flowId` | flows:read |
| `get_collected_data` | What a flow collected: counts and field types only, never the values. | `flowId`, `fieldType`, `limit` | flows:read |

## Automations (flows)

Flow platforms: `instagram`, `whatsapp`, `messenger`, `telegram`. A flow belongs to one connected account. YouTube comment automations are built with `create_youtube_comment_flow` (see below), not `generate_flow` or `create_flow`.

| Tool | Purpose | Key args | Scope | Confirm |
|---|---|---|---|---|
| `generate_flow` | Build a draft from a description, in the background (10 to 30 s). Expensive bucket. | `description` (10 to 2,000 chars), `platform`, `accountId`, `businessContext`, `variants` (1 to 3), `iterateOnFlowId` (rebuilds a flow the AI made and nobody edited), `allowFollowGate` (Instagram: only people who follow get the reward; pass it only when the user asked) | flows:write | no |
| `create_automation` | Draft from an outcome sentence, returns a plain-language preview. Never goes live. | `outcome`, `accountId` | flows:write | no |
| `generate_multiple_flows` | Rebuild a whole setup (up to 10 drafts), for example migrating from another tool. Starter plan and up. | `description`, `accountId` | flows:write | yes |
| `create_flow` | Empty draft to build node by node. | `name`, `accountId`, `platformUserId`, `platform`, `trigger` | flows:write | no |
| `create_youtube_comment_flow` | YouTube comment automation as a draft: public replies to comments on the channel's videos and Shorts, on every comment or only those with a keyword. In the `flows-advanced` group. | `accountId`, `name`, `keywords`, `videoIds`, `replies` (1 to 10), `replyDelaySeconds`, `postCapPerHour`, `postCapPerDay`, `postCapTotal` | flows:write | no |
| `list_flows` | Browse flows. `mode`: `search` finds one by name (`query`); `rank` ranks them by `metric` (`triggers`, `completions`, `unique_users`, `button_clicks`). A live flow with unpublished changes has `hasPendingChanges: true`. | `mode`, `query`, `metric`, `status`, `limit`, `sortBy`, `sortOrder`, `cursor`, `accountId` | flows:read | no |
| `get_flow` | One flow with nodes and edges (`nodeId` for one node). Each step lists its `outputs` (handle, label, where it leads); each edge has an `id`. A live flow with unpublished changes returns `pendingChanges`; `version: "pending"` returns the unpublished steps (`live`, the default, the version people get). | `flowId`, `nodeId`, `version` | flows:read | no |
| `get_flows` | Up to 20 flows in one call, each in the same shape as `get_flow`, with a result per flow. In the `flows-advanced` group. | `flowIds` or `filter` (`status`, `nameContains`), `version` | flows:read | no |
| `summarize_flow_purpose` | One sentence about a flow. | `flowId` | flows:read | no |
| `list_system_templates` | Ready-made automation templates. | `category`, `limit`, `cursor` | flows:read | no |
| `update_flow` | Rename or change description. | `flowId` or `flowName`, `name`, `description` | flows:write | no |
| `update_node` | Change one step. Merges, never replaces. On a live flow the change is saved as unpublished changes. | `flowName`, `nodeId` (id or label), `text`, `link`, `keywords`, `data`, `name` | flows:write | no |
| `add_node`, `delete_node` | Add or remove a step. `add_node` can add a `follow_gate` (with `allowFollowGate: true`, Instagram only). On a live flow the change is saved as unpublished changes. | `flowId` or `flowName`, `type`, `position`, `data`, `allowFollowGate`, `nodeId` | flows:write | no |
| `add_edge`, `update_edge`, `delete_edge` | Connect, re-route or remove a connection; on a live flow the change is saved as unpublished changes. Name the output in `sourceHandle` by handle (`button-0`, `yes`, `followed`) or by button label; leave it out for a step's plain next output. One connection per button or branch: use `update_edge` to send it elsewhere. A wrong output is refused with the list of valid ones. | `flowId` or `flowName`, `source`, `target`, `sourceHandle`, `edgeId`, `newTarget` | flows:write | no |
| `duplicate_flow` | Copy to a new draft. | `flowName`, `newName` | flows:write | no |
| `bulk_update_flows` | Edit up to 50 flows at once. | `flowIds`, `filter`, `patch` | flows:write | no |
| `activate_flow` | Turn a flow on. Runs the same checks as the Turn on button: placeholders, plan, keyword conflicts (returned as `warnings`). The confirmation names the flow and the account it messages from; with an API key, `confirm: true` runs it in one call. | `flowName` or `flowId`, `confirm` | flows:write | yes |
| `bulk_activate_flows` | Turn on up to 50 flows, each with the same checks as `activate_flow`. One confirmation names the set; with an API key, `confirm: true` runs it in one call. A result per flow: one that cannot go live does not stop the rest. In the `flows-advanced` group. | `flowIds` or `filter`, `confirm` | flows:write | yes |
| `deactivate_flow` | Turn a flow off. Refused while the flow has unpublished changes (`current: "pending_changes"`). | `flowName` or `flowId` | flows:write | no |
| `publish_flow_changes` | Put a live flow's unpublished changes live, after the same checks as turning a flow on. A paused flow stays paused. With an API key: `confirm: true` without `expectedRev` returns a preview (steps added, changed and removed, people partway through a removed step, `rev`), then `confirm: true` with `expectedRev` set to that `rev` publishes. | `flowName` or `flowId`, `confirm`, `expectedRev` | flows:write | yes |
| `bulk_publish_flow_changes` | Put the unpublished changes of up to 50 live flows live, each with the same checks as `publish_flow_changes`. A `filter` keeps only flows with changes. With an API key: `confirm: true` without `expectedRevs` returns a preview and `rev` per flow, then `confirm: true` with `expectedRevs` (flow id to rev) publishes; a flow edited after its preview is refused. In the `flows-advanced` group. | `flowIds` or `filter`, `confirm`, `expectedRevs` | flows:write | yes |
| `discard_flow_changes` | Drop a live flow's unpublished changes; people keep getting the live version. Same two steps as `publish_flow_changes`. Dropped changes can be restored from the flow in SociaHive while they are kept. | `flowName` or `flowId`, `confirm`, `expectedRev` | flows:write | yes |
| `get_flow_revisions`, `revert_flow_to_version` | History and undo for a flow. On a live flow a revert is saved as unpublished changes. | `flowId`, `targetVersion` | flows:read / flows:write | no |
| `delete_flow` | Move a flow to the trash (30 days). | `flowName` or `flowId` | flows:write, agent:destructive | yes |
| `restore_flow` | Bring a flow back from the trash as a draft (off until turned on). | `flowName` or `flowId` | flows:write | no |

Edits to a live flow (published or paused) are saved as unpublished changes, and their answer has `pendingChanges: true`; people keep getting the live version until `publish_flow_changes`. `get_flow` reports `build.status` while a flow is still being built; edits wait until it is `ready`.

### Comment trigger settings

Instagram and YouTube comment triggers. Set on the trigger step with `update_node`, as `data: { triggers: [{ config: { ... } }] }`; only the keys sent change. Caps are whole numbers from 1 to 1000; `null` removes one. They count the comment reply and keyword replies, and over a cap the public reply is skipped while the DM still goes.

| Key | What it does |
|---|---|
| `comment_reply_post_cap_per_hour` | At most this many public replies on one post in a clock hour. |
| `comment_reply_post_cap_per_day` | At most this many public replies on one post in 24 hours, counted from the first reply; replies resume when they end. |
| `comment_reply_post_cap_total` | At most this many public replies on one post overall. |
| `comment_reply_disabled_media_ids` | Posts (up to 100 media ids) where the trigger sends no public reply; DMs still go. `null` switches them back on. |

### YouTube comment automations

YouTube has no DMs, so the public reply is the whole automation: one trigger step, no other steps. `create_youtube_comment_flow` builds it as a draft:

- `keywords`: reply only to comments containing one of them. Omit to reply to every comment.
- `videoIds`: video or Short ids, or their links. Omit for every video and Short, new ones included.
- `replies`: 1 to 10 reply texts, up to 10,000 characters each. With several, they take turns.
- `replyDelaySeconds`: 0, 60, 300, 900, 1800 or 3600.
- `postCapPerHour`, `postCapPerDay`, `postCapTotal`: per-video reply limits, as in the table above.

It is created off; `activate_flow` turns it on after the user agrees, and its `warnings` list anything that would stop that. Find it later with `list_flows` and `platform: "youtube"`. To change it, `update_node` on the trigger step with `data: { triggers: [{ config: { ... } }] }`: the keys above plus `keywords`, `reaction_type` (`"keyword"` or `"any"`), `comment_reply_templates` (the replies) and `comment_reply_delay_s`. To change the videos, send `media_ids` together with `select_all_posts` and `select_all_future` (`true` with an empty list for every video, `false` with ids). `duplicate_flow` copies one, for example one per topic. `get_capabilities` lists `automation` for YouTube when the account can use it.

## Contacts and growth tools

Broadcasts, sequences, landing pages, widgets, ref links and tags work on Connect keys and OAuth sign-in (an app connected before 2026-10-29 must reconnect to get these scopes). `capture_lead` and `resolve` need `accounts:write` (a custom key, or an OAuth client that requests it). Several also need a Starter plan or higher. Do not suggest them unless the user asked for the feature.

| Tool | Purpose | Scope | Confirm |
|---|---|---|---|
| `create_broadcast`, `create_sequence` | Draft a one-off or drip message to contacts. Never sends. | broadcasts:write, sequences:write | yes |
| `create_landing_page`, `create_growth_widget` | Disabled drafts the user enables in SociaHive. | growth_tools:write | yes |
| `create_ref_url` | Tracked link that counts clicks. Only `name` is required. Without `flow_id` it opens the account on `platform` (Instagram, the default: its profile; Messenger, Telegram or WhatsApp: a chat); with `flow_id` it opens that automation. WhatsApp only: `messageText` is the chat's opening text (`{code}` marks where the code goes, else it is added at the end; up to 300 characters), `plainCode: true` writes the code without `REF_`. | growth_tools:write | no |
| `get_pixel_embed` | Pixel install snippet. | analytics:read | no |
| `search_tags`, `create_tag`, `find_references` | Contact tags. | tags:read, tags:write | no |
| `capture_lead`, `resolve` | Record a lead; answer a support conversation from the knowledge base. | accounts:write | no |

## Not available to agents

Disconnecting accounts, exporting collected lead values, removing a post's automation. If asked, say it is done in the SociaHive dashboard.

## MCP resources

Readable without a tool call: `sociahive://platforms`, `sociahive://trigger-types`, `sociahive://node-types`, `sociahive://post-statuses`, `sociahive://flows`, `sociahive://posts/upcoming`, `sociahive://accounts`.
