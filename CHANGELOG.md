# Changelog

All notable changes to this repository are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The MCP server itself runs on SociaHive's side and changes without a release here. This file covers the manifests, the skill and the setup docs in this repository.

## [1.1.19] - 2026-12-28

### Added

- Tool catalog: `list_youtube_comments`, `moderate_youtube_comments` and `set_youtube_captions`; `list_facebook_posts`, `update_facebook_post`, `delete_facebook_post`, `list_facebook_comments`, `moderate_facebook_comments` and `reply_to_facebook_comment`.
- Post options: Facebook Reels (`contentType: "reel"`), `fb_cta_type`, `fb_cta_link`, `fb_target_countries`, `yt_captions_url` and `yt_captions_language`.
- CLI reference: `youtube comments`, `youtube moderate`, `youtube captions` and the `facebook` commands (CLI 0.6.0).

## [1.1.18] - 2026-12-28

### Added

- Tool catalog: `list_youtube_videos`, `update_youtube_video`, `list_youtube_playlists` and `add_to_youtube_playlist`, for the videos already on a connected YouTube channel, and the post options `yt_playlist`, `yt_notify_subscribers`, `yt_embeddable` and `yt_license`.
- CLI reference: `youtube videos`, `youtube update`, `youtube playlists`, `youtube playlist-add` and `posts thumbnail` (CLI 0.5.0).

### Changed

- A video's cover image is also sent to Facebook video posts.

## [1.1.17] - 2026-12-27

### Added

- Tool catalog: `set_youtube_thumbnail` (a new custom thumbnail on the YouTube video or Short a post already published) and the `yt_thumbnail_url` option for posts that are not live yet.

## [1.1.16] - 2026-11-30

### Added

- Tool catalog: `detach_post_automation` (take the automation off a scheduled post) and `retry_failed_post_platforms` (send again only the platforms that failed on a post). Both ask for confirmation.
- Facebook: a `facebook` post goes to the connected Page; personal profiles cannot be posted to.

## [1.1.15] - 2026-11-30

### Added

- Tool catalog: `get_flows` reads up to 20 automations in one call, `bulk_activate_flows` turns on up to 50 with one confirmation, and `bulk_publish_flow_changes` puts the unpublished changes of up to 50 live automations live (a preview and `rev` per flow, then `expectedRevs`). Each takes `flowIds` or a `filter` and returns a result per flow.
- Rate limits: a refused call does not count, and each bulk call counts once.

## [1.1.14] - 2026-11-29

### Changed

- Tool catalog: `list_published_media` is Instagram only; posts on YouTube, TikTok and other platforms are in `list_scheduled_posts`. `list_scheduled_posts` returns 20 posts per page unless `limit` is set. `list_account_destinations` returns an empty list for a platform without destinations, such as YouTube.

## [1.1.13] - 2026-11-25

### Changed

- Tool catalog: `get_post_analytics` lists the newer post numbers. Instagram Reel: `reels_skip_rate`. YouTube video: average view percentage, engaged views, the engaged-view rate, and views and watch minutes from subscribers and non-subscribers.

## [1.1.12] - 2026-11-25

### Changed

- Rate limits: 300 reads per minute (was 120).
- Confirmation: at most 20 confirmations wait at once per user. `confirm_superseded` (the token was replaced by newer ones and never ran: get a fresh one) is told apart from `confirm_already_consumed` (check whether the action happened first).

## [1.1.11] - 2026-11-21

### Changed

- Tool groups: every client now gets every tool when it connects, Claude Code included. `list_toolsets` and `enable_toolset` are listed only on a connection that asked for groups with `?toolsets=a,b` or `X-MCP-Toolsets`.

## [1.1.10] - 2026-11-19

### Added

- `create_youtube_comment_flow`: build a YouTube comment automation (public replies to comments on videos and Shorts, on a keyword or every comment, with rotating reply texts, a delay and per-video limits) as a draft; `activate_flow` turns it on. It is in the `flows-advanced` group.

### Changed

- `get_capabilities` lists `automation` for YouTube when the account can use YouTube comment automations.
- Tool catalog: editing a YouTube comment automation with `update_node`, and copying it with `duplicate_flow`.

## [1.1.9] - 2026-11-05

### Changed

- Confirmation: `activate_flow` and `upload_media_from_url` ask for confirmation before they run. With an API key they also run in one call with `confirm: true`; with OAuth sign-in only the `__confirmToken` call confirms. `arm_post_automation`, `publish_flow_changes` and `discard_flow_changes` take `confirm: true` twice with an API key: a preview first, then the call with its `contentHash` or `expectedRev`.
- Deleting: the skill now describes `delete_scheduled_post`, `bulk_delete_scheduled_posts` and `delete_flow` (after a confirmation, with the `agent:destructive` permission) and `restore_scheduled_post` and `restore_flow`. Restoring needs no confirmation, and `restore_scheduled_post` finds a post by `postId` or `postText`.
- Live flows: edits to a published or paused flow are saved as unpublished changes. `publish_flow_changes` and `discard_flow_changes` are documented, with `pendingChanges` and `version: "pending"` in `get_flow`, `hasPendingChanges` in `list_flows`, and `deactivate_flow` refused while changes are waiting.
- `arm_post_automation` is documented in the comment-to-DM workflow; it was listed as unavailable to agents.
- Tool groups: `list_toolsets`, `enable_toolset`, the groups, `?toolsets=` and `X-MCP-Toolsets`.
- Tool catalog: `create_ref_url` (`messageText`, `plainCode`, what a link without `flow_id` opens), Reels watch time in `get_post_analytics`, `options` and `contentType` in `get_scheduled_post`, the `li_document`, `li_document_title` and `yt_upload_now` options, and the per-post public reply caps on comment triggers.
- CLI reference: `flows list --query/--stats/--metric/--account-id`, `flows update-edge`, `delete-edge`, `publish-changes`, `discard-changes`, `restore`, `posts arm`, `posts restore`, `ref-url create --plain-code --message-text` (CLI 0.4.0 or later), and the requirements of `posts delete` and `flows delete`.

## [1.1.8] - 2026-11-04

### Changed

- `list_flows` takes a `mode`: `search` finds a flow by name (`query`), `rank` ranks flows by performance (`metric`). It replaces `search_flows` and `list_flows_with_stats`.
- `list_published_media` takes a `mode`: `latest` returns the newest item, `id` one item by id (`id`), `search` caption search results (`query`). It replaces `get_latest_published_media`, `get_published_media` and `search_published_media`.
- The replaced tools still answer by name, so existing scripts keep working, but they are no longer in the tool list.

## [1.1.7] - 2026-10-30

### Added

- `request_media_upload` and `finalize_media_upload`: upload a file that has no public URL, such as a local file or one in a private Google Drive. The agent sends the file itself with `PUT`, so it needs to be able to run code.

## [1.1.6] - 2026-10-29

### Added

- `update_edge`: send a button or branch to another step without deleting it.
- `arm_post_automation`: make the comment automation attached to a scheduled post go live with the post, after the user agrees.

### Changed

- Connections are named by output. `add_edge` takes a button's handle or label in `sourceHandle` and refuses an output the step doesn't have; `delete_edge` can name the connection by step and output; `get_flow` lists each step's outputs and each edge's id. The graph tools take `flowName` as well as `flowId`.

## [1.1.5] - 2026-10-29

### Added

- Delete and restore: `delete_flow`, `delete_scheduled_post`, `bulk_delete_scheduled_posts`, `restore_flow` and `restore_scheduled_post`, each after a confirmation. Connected AI apps can delete up to 50 items a day.

### Changed

- Broadcast, sequence, growth-tool and tag tools work on Connect keys and OAuth sign-in. Reconnect an app connected before 2026-10-29 to get them.
- Editing a live flow: turn it off, edit, turn it on again, or edit a copy while it keeps running.

## [1.1.4] - 2026-10-27

### Changed

- Tool names updated to match the MCP server: `list_plugs` is now `list_post_milestone_actions` and `arm_plug` is now `add_post_milestone_action`; `manage_posting_slots` is replaced by `list_posting_slots`, `add_posting_slot`, `update_posting_slot` and `delete_posting_slot`.
- `find_next_slot` no longer holds the slot it returns.

## [1.1.3] - 2026-10-26

### Changed

- Accounts: when the user names an account, pass its @handle as `accountId` on any tool, including `platforms[].accountId`. A handle that isn't connected, or one that fits several accounts, comes back with the connected accounts so you can ask the user. Results include `actedOnAccount`, the account actually used.

## [1.1.2] - 2026-10-25

### Added

- The follow check: `generate_flow` and `add_node` take `allowFollowGate` to build an Instagram "Ask to follow" step, so only people who follow the account get the reward. Workflow 5 explains when to use it.

### Removed

- `list_tags` from the tool catalog: the server does not offer it. Use `search_tags`.

## [1.1.1] - 2026-10-25

### Changed

- AI images (`generate_post_image`) cost 5 AI credits each instead of counting against a monthly allowance; running out fails with `credits_exhausted`.
- `upload_media_from_url` also takes `file`: in ChatGPT, an image from the conversation, including one ChatGPT made.

## [1.1.0] - 2026-10-20

### Added

- The skill and tool catalog cover the scheduler tools now open to customers: posting slots (`find_next_slot`, `manage_posting_slots`, `nextSlot`), signatures, the media library, alt text and video covers, duplicate a post, short-link clicks, RSS feeds written by AI, plugs, and on Studio, Pro and Agency AI images, client review links and client invite links.
- The 13 newer networks (Telegram, Discord, Slack, Mastodon, Lemmy, Tumblr, Dev.to, Hashnode, WordPress, Listmonk, Dribbble, Twitch, Kick), with destinations (`list_account_destinations`) and articles.
- Pinterest boards: `list_pinterest_boards` and `metadata.boardId`.
- README links to the Node and Python SDKs and the n8n node.

### Changed

- 22 networks instead of 9 in the descriptions of every manifest and in `server.json` (1.0.2).
- The setup wizard note: `npx @sociahive/mcp add` now covers Codex and Gemini CLI.

## [1.0.0] - 2026-10-18

### Added

- Plugin manifests so SociaHive installs from each tool's plugin system: Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), Codex (`.codex-plugin/`, `.agents/plugins/marketplace.json`), Grok Build (`.grok-plugin/`) and a Gemini CLI extension (`gemini-extension.json`, `GEMINI.md`).
- The `sociahive` skill (`skills/sociahive/SKILL.md`, copied to the root `SKILL.md`): which MCP tool to use for which job, the CLI commands, the plan requirement and the safety rules.
- Install steps for each tool, `npx skills add sociahive/sociahive-mcp` and `npx @sociahive/mcp add`.

### Changed

- Setup leads with OAuth 2.1 sign-in on first use instead of pasting an API key into a config file. API keys still work.
- The README now covers the plugins, the skill and the CLI, and states that MCP, API and CLI access need the 7-day trial or a paid plan.

## Before 1.0.0 (registry listing, 2026-08-15)

First public version of this repository, before it had a release tag.

### Added

- `server.json`: the MCP registry manifest for `com.sociahive/sociahive`, a streamable HTTP remote at `https://www.sociahive.com/api/mcp`.
- A README with setup for Claude Code, Claude, Cursor and other MCP clients, and the safety model (scoped API keys, confirmation before publishing now, automations created as drafts).

[1.1.0]: https://github.com/sociahive/sociahive-mcp/releases/tag/v1.1.0
[1.0.0]: https://github.com/sociahive/sociahive-mcp/releases/tag/v1.0.0
