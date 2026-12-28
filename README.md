# sprkly MCP server and plugin

Run your social media by talking to your AI app.

- Save ideas, schedule posts, answer comments and see what worked, all from one chat.
- It posts to Instagram, TikTok, YouTube, Threads, Facebook, Bluesky, X, LinkedIn, Telegram and Pinterest.
- It works in Claude, ChatGPT, Cursor, Codex, VS Code and any app that takes a remote MCP server.
- 91 tools. Every plan, Free too.

**Endpoint:** `https://sprkly.app/api/mcp`
**Transport:** Streamable HTTP
**Sign-in:** OAuth. You sign in to sprkly in your browser the first time. No API key in any file.
**Setup for each app:** https://sprkly.app/docs/ai-agents

This repo holds the plugin files and this page. sprkly hosts the server, and its code is closed.

## Try these first

> I want to post about our oat latte. Give me some ideas, then save the best one.

> Post this photo to Instagram and Facebook on Thursday at 6pm.

> How did last week go for us?

> Is anyone waiting for a reply?

## Install

### Claude (web, desktop, mobile, Cowork)

1. Open Settings, then Connectors, then Add custom connector.
2. Paste `https://sprkly.app/api/mcp` and click Add.
3. Click Connect, sign in to sprkly and approve.

### Claude Code

```bash
claude mcp add --transport http sprkly https://sprkly.app/api/mcp
```

Then type `/mcp`, pick sprkly and sign in.

### ChatGPT

1. In Settings, Advanced, turn Developer mode on.
2. In Settings, Connectors, click Create.
3. Paste `https://sprkly.app/api/mcp`, name it sprkly and click Create.
4. Click Connect, sign in and approve.

Needs a Business, Enterprise or Edu plan.

### Cursor

- Install the sprkly plugin. It adds the MCP server, a skill, a rule and three commands.
- Or add the server by hand in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sprkly": {
      "url": "https://sprkly.app/api/mcp"
    }
  }
}
```

- Reload Cursor. When sprkly shows in the MCP list, approve the sign-in.

### Codex

Add this to `~/.codex/config.toml`, then run `codex mcp login sprkly`:

```toml
[mcp_servers.sprkly]
url = "https://sprkly.app/api/mcp"
auth = "oauth"
```

### Any Streamable HTTP client

```json
{
  "mcpServers": {
    "sprkly": {
      "type": "http",
      "url": "https://sprkly.app/api/mcp"
    }
  }
}
```

VS Code, Grok, Muse and scripts with an API key: https://sprkly.app/docs/ai-agents

## Plans

- The MCP server is on every plan, Free too.
- Some tools need a paid plan, like Repost, competitors and post approval. On Free, they tell you so.
- See the plans: https://sprkly.app/checkout

## All 91 tools

A pencil (✏️) means the tool can change something. The rest only read.

<details open>
<summary><b>Ideas</b> (6)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_idea_formats` | List idea formats | "I want to post about our oat latte. Ideas?" |
| `sprkly_draft_post` ✏️ | Save an idea from your AI | "Save this idea: we now open at 7." |
| `sprkly_list_ideas` | See your saved ideas | "What ideas are in my To do list?" |
| `sprkly_get_idea` | Open one idea | "Read me the whole winter latte idea." |
| `sprkly_update_idea` ✏️ | Change an idea | "The latte idea is underway now. Move it." |
| `sprkly_delete_idea` ✏️ | Delete an idea | "Yes, delete the old summer sale idea." |

</details>

<details open>
<summary><b>Posts</b> (15)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_scheduled_posts` | See what is queued | "What's going out this week?" |
| `sprkly_schedule_post` ✏️ | Schedule a post | "Go ahead, post the latte photo Thursday 6pm." |
| `sprkly_update_scheduled_post` ✏️ | Move or edit a queued post | "Friday's post should go Saturday at 9." |
| `sprkly_delete_scheduled_post` ✏️ | Delete a queued post | "Tuesday's post is old news. Yes, scrap it." |
| `sprkly_restore_from_bin` ✏️ | Bring back a deleted post or idea | "Oops, I need that Tuesday post back." |
| `sprkly_repost` ✏️ | Post an old hit again | "Yes, run last week's latte Reel again Wed." |
| `sprkly_get_post_status` | Check if a post went out | "Did Friday night's Reel actually go out?" |
| `sprkly_validate_post_policy` | Check a post before you schedule it | "Will this video pass TikTok's rules?" |
| `sprkly_get_platform_limits` | Look up posting limits | "How long can TikTok and YouTube captions be?" |
| `sprkly_get_tiktok_posting_options` | See your TikTok privacy choices | "Who can I let see my TikToks?" |
| `sprkly_list_pinterest_boards` | See your Pinterest boards | "Show me the boards I can pin to." |
| `sprkly_create_pinterest_board` ✏️ | Make a Pinterest board | "Yes, make a public board for Winter drinks." |
| `sprkly_find_sounds` | Find a trending sound | "Find me a chill song for this Reel." |
| `sprkly_request_post_approval` ✏️ | Hold a post for approval | "Don't send Wed's post until I've OK'd it." |
| `sprkly_get_post_approval_status` | Check an approval | "Has the New Year post been approved?" |

</details>

<details>
<summary><b>Calendar, posting times and groups</b> (20)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_calendar_events` | See your calendar days | "Anything big on our calendar in January?" |
| `sprkly_save_calendar_dates` ✏️ | Put dates on your calendar | "Yes, mark 1 March as our spring sale." |
| `sprkly_add_calendar_link` ✏️ | Add a calendar by its link | "Yes, add our content calendar from its link." |
| `sprkly_list_added_calendars` | See your added calendars | "Which calendars did I hook up?" |
| `sprkly_remove_added_calendar` ✏️ | Remove an added calendar | "That old work calendar can go. Remove it." |
| `sprkly_list_posting_slots` | See your posting times | "When do my queued posts usually go out?" |
| `sprkly_set_posting_slots` ✏️ | Set your posting times | "Make Instagram 9am, Monday to Friday only." |
| `sprkly_set_reminder_default` ✏️ | Set your usual reminder | "Nudge me an hour before planned posts." |
| `sprkly_get_brand_voice` | Write in your brand voice | "Write a caption that sounds like us." |
| `sprkly_set_brand_voice` ✏️ | Save your brand voice | "From now on: playful captions, no emojis." |
| `sprkly_list_hashtag_groups` | Use your saved hashtags | "Pull up my coffee hashtags." |
| `sprkly_save_hashtag_group` ✏️ | Save a set of hashtags | "Keep #coffee and #latteart as Coffee." |
| `sprkly_delete_hashtag_group` ✏️ | Delete a hashtag set | "Summer's over. Yes, delete those hashtags." |
| `sprkly_list_account_groups` | See your account groups | "What's in my Cafe group?" |
| `sprkly_save_account_group` ✏️ | Group your accounts | "Bundle my Instagram and Facebook as Cafe." |
| `sprkly_delete_account_group` ✏️ | Delete an account group | "I'm done with the Cafe group. Delete it." |
| `sprkly_list_schedule_links` | See your shared schedule links | "Which schedule links have I shared?" |
| `sprkly_save_schedule_link` ✏️ | Share your schedule by link | "Yes, give my designer a link to Instagram." |
| `sprkly_revoke_schedule_link` ✏️ | Stop a shared link | "Cut off the old designer's link. I'm sure." |
| `sprkly_set_planning_settings` ✏️ | Set your weekly goal and time zone | "Let's aim for 5 posts a week." |

</details>

<details>
<summary><b>Photos and videos</b> (4)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_upload_media` ✏️ | Upload files from your computer | "Upload the 5 cake photos in my folder." |
| `sprkly_add_media_from_url` ✏️ | Save a photo or video from a link | "Grab the clip at my Drive link for later." |
| `sprkly_list_media` | See your photos and videos | "Which videos did I upload lately?" |
| `sprkly_delete_media` ✏️ | Delete a photo or video | "That blurry photo? Delete it, I'm sure." |

</details>

<details>
<summary><b>Your numbers</b> (9)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_get_analytics` | Ask how a post did | "How did the chocolate cake post do?" |
| `sprkly_get_audience` | See who follows you on Instagram | "Are we gaining or losing followers?" |
| `sprkly_get_engagement_summary` | Ask how last week went | "How did last week go for us?" |
| `sprkly_get_automation_insights` | See what your auto replies did | "Are the auto replies doing anything?" |
| `sprkly_refresh_analytics` ✏️ | Get your newest post numbers | "Pull the newest numbers, please." |
| `sprkly_export_csv` | Get your numbers as a spreadsheet | "I need the last 90 days in a spreadsheet." |
| `sprkly_list_digests` | See your weekly emails | "Who gets our Monday email?" |
| `sprkly_save_digest` ✏️ | Set up a weekly email | "Email me our numbers every Monday." |
| `sprkly_delete_digest` ✏️ | Delete a weekly email | "Yes, delete the email to our old partner." |

</details>

<details>
<summary><b>Competitors</b> (5)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_competitors` | Check the accounts you watch | "How big is the bakery next door now?" |
| `sprkly_get_rival_ideas` | Get post ideas from rivals | "What works for the bakery next door?" |
| `sprkly_add_competitor` ✏️ | Start watching another account | "Keep an eye on the bakery next door." |
| `sprkly_remove_competitor` ✏️ | Stop watching an account | "Yes, take the bakery off my list for good." |
| `sprkly_refresh_competitors` ✏️ | Get rivals' newest numbers | "Can you look at the bakery again, right now?" |

</details>

<details>
<summary><b>Auto replies on Instagram and TikTok</b> (16)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_automation_templates` | See the ready-made auto replies | "Can Instagram answer comments for us?" |
| `sprkly_create_automation_from_template` ✏️ | Turn on an auto reply | "Yes, go live. CAKE gets our menu." |
| `sprkly_list_automations` | See which auto replies are on | "What is replying for us right now?" |
| `sprkly_get_automation` | Read what an auto reply says | "Remind me what CAKE sends people." |
| `sprkly_pause_automation` ✏️ | Pause an auto reply | "Hold the CAKE reply, the oven broke." |
| `sprkly_resume_automation` ✏️ | Turn an auto reply back on | "The oven is fixed. CAKE can reply again." |
| `sprkly_update_automation` ✏️ | Change what an auto reply says | "Yes, use those new words for CAKE." |
| `sprkly_archive_automation` ✏️ | Put an auto reply away | "File away the spring reply, we're done." |
| `sprkly_restore_automation` ✏️ | Bring back an auto reply | "Spring is near. Get that old reply back." |
| `sprkly_delete_automation` ✏️ | Delete an auto reply for good | "Yes, delete the old spring reply for good." |
| `sprkly_pause_account_automations` ✏️ | Stop all replies on one account | "Stop every auto reply, we're closed today." |
| `sprkly_get_automation_basics` | See your default DM reply | "If someone DMs "hiya", what do they get?" |
| `sprkly_set_automation_basics` ✏️ | Set your default DM reply | "Yes, make that our reply to other DMs." |
| `sprkly_get_automation_usage` | Check your auto reply limit | "How many people have we messaged this month?" |
| `sprkly_export_automation_template` | Save an auto reply as a template | "Can I copy CAKE to our other shop?" |
| `sprkly_import_automation_template` ✏️ | Check a shared reply template | "A friend sent me a reply. Is it any good?" |

</details>

<details>
<summary><b>Inbox and people</b> (10)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_list_leads` | See who asked for your link | "Who wanted the cake menu this week?" |
| `sprkly_list_inbox_threads` | See who is waiting for an answer | "Is anyone waiting to hear from us?" |
| `sprkly_get_inbox_thread` | Read one conversation | "What did the cake order person ask?" |
| `sprkly_reply_to_dm` ✏️ | Answer a DM | "Yes, send that to the cake order." |
| `sprkly_reply_to_comment` ✏️ | Reply to a comment | "Yes, post that thank you under it." |
| `sprkly_moderate_comment` ✏️ | Hide or delete a comment | "Yes, hide that spam one." |
| `sprkly_update_conversation` ✏️ | Take over a chat | "I'll answer this one myself." |
| `sprkly_update_lead` ✏️ | Mark a person as a customer | "They bought the cake! Note that down." |
| `sprkly_tag_leads` ✏️ | Tag a group of people | "Both of these are coming to tasting night." |
| `sprkly_check_inbox` ✏️ | Check for new messages now | "A regular says she wrote. Can you look?" |

</details>

<details>
<summary><b>Account and plan</b> (6)</summary>

| Tool | What it does | Say this |
|---|---|---|
| `sprkly_get_account_summary` | Get a quick account check | "Give me the morning check on our account." |
| `sprkly_list_connected_social_accounts` | See your connected accounts | "Are Instagram and TikTok still linked?" |
| `sprkly_list_profiles` | See where your agent can post | "Where can you post for me?" |
| `sprkly_get_billing_summary` | Check your plan and dates | "When does our plan run out?" |
| `sprkly_create_checkout_link` ✏️ | Get a link to buy a plan | "Yes, send me the link for Creator." |
| `sprkly_disconnect_account` ✏️ | Disconnect an account | "Yes, unlink our old Threads account." |

</details>

## Safety

- Read-only tools are marked read-only, so your AI app can tell them apart.
- `sprkly_schedule_post` checks each app's rules first. A mistake shows in the chat, not at posting time.
- Reading your inbox, sharing your schedule, deleting files and disconnecting accounts each need their own permission. They stay off until you allow them.
- No tool connects an account for you, pays for you or sends a failed post again.

## What is in this repo

| Path | What it is |
|---|---|
| `.cursor-plugin/plugin.json` | The plugin manifest |
| `.mcp.json` | The hosted MCP server |
| `skills/sprkly/SKILL.md` | How to post well with sprkly |
| `rules/sprkly.mdc` | Safety rules for posting |
| `commands/sprkly-save-idea.md` | Turn a topic into a saved idea |
| `commands/sprkly-schedule-post.md` | Schedule a post |
| `commands/sprkly-check-queue.md` | See what is queued |
| `server.json` | MCP Registry entry |
| `glama.json` | Glama listing |

## Support

- Setup and docs: https://sprkly.app/docs/ai-agents
- Issues: this repo's issue tracker
- Email: hello@sprkly.app

## License

MIT for the files in this repo. The sprkly service has its own terms at https://sprkly.app/terms.
