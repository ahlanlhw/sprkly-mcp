# sprkly MCP server and plugin

Run your social media by talking to your AI app.

- Save ideas, schedule posts, answer comments and see what worked, all from one chat.
- It posts to Instagram, TikTok, YouTube, Threads, Facebook, Bluesky, X, LinkedIn, Telegram and Pinterest.
- It works in Claude, ChatGPT, Cursor, Codex, VS Code and any app that takes a remote MCP server.
- 23 tools that do everything the app's screens do for posts, ideas, numbers and replies. Every plan, Free too.

**Endpoint:** `https://sprkly.app/api/mcp`
**Transport:** Streamable HTTP
**Sign-in:** OAuth. You sign in to sprkly in your browser the first time. No API key in any file.
**Setup for each app:** https://sprkly.app/docs/ai-agents

This repo holds the plugin files and this page. sprkly hosts the server, and its code is closed.

## Try these first

> Give me hooks for my oat latte post, then save the best one as an idea.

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

## All 23 tools

- Each tool has a few actions. Your AI app picks the right one from what you say.
- A pencil (✏️) means the tool can change something. The rest only read.
- The old tool names from before 2.0.0 still work.

<details open>
<summary><b>Get ideas, hooks and structures</b> <code>sprkly_get_ideas</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `hooks_and_structures` | Get hooks for a post | "Give me hooks for my oat latte post." |
| `hooks_and_structures` | Get a structure for a post | "Give me a structure for my oat latte post." |
| `board` | See your saved ideas | "What ideas are in my To do list?" |
| `one` | Open one idea | "Read me the whole winter latte idea." |
| `prompts` | Get prompts to start from | "Ask me something that turns into a post." |

</details>

<details open>
<summary><b>Save an idea</b> <code>sprkly_save_idea</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `new` | Save an idea from your AI | "Save this idea: we now open at 7." |
| `change` | Change an idea | "The latte idea is underway now. Move it." |

</details>

<details open>
<summary><b>Schedule a post</b> <code>sprkly_schedule_post</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| - | Schedule a post | "Go ahead, post the latte photo Thursday 6pm." |

</details>

<details>
<summary><b>Check your posts</b> <code>sprkly_get_posts</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `queue` | See what is queued | "What's going out this week?" |
| `one` | Check if a post went out | "Did Friday night's Reel actually go out?" |
| `approval` | Check an approval | "Has the New Year post been approved?" |

</details>

<details>
<summary><b>Change a post</b> <code>sprkly_update_post</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `edit` | Move or edit a queued post | "Friday's post should go Saturday at 9." |
| `repost` | Post an old hit again | "Yes, run last week's latte Reel again Wed." |
| `hold_for_approval` | Hold a post for approval | "Don't send Wed's post until I've OK'd it." |
| `restore` | Bring back a deleted post or idea | "Oops, I need that Tuesday post back." |

</details>

<details>
<summary><b>See your numbers</b> <code>sprkly_get_numbers</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `posts` | Ask how a post did | "How did the chocolate cake post do?" |
| `audience` | See who follows you on Instagram | "Are we gaining or losing followers?" |
| `week` | Ask how last week went | "How did last week go for us?" |
| `auto_replies` | See what your auto replies did | "Are the auto replies doing anything?" |
| `competitors` | Check the accounts you watch | "How big is the bakery next door now?" |
| `competitor_ideas` | Get post ideas from rivals | "What works for the bakery next door?" |
| `csv` | Get your numbers as a spreadsheet | "I need the last 90 days in a spreadsheet." |

</details>

<details>
<summary><b>Reply to a comment or DM</b> <code>sprkly_reply</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `comment` | Reply to a comment | "Yes, post that thank you under it." |
| `dm` | Answer a DM | "Yes, send that to the cake order." |

</details>

<details>
<summary><b>Read your inbox</b> <code>sprkly_get_inbox</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `chats` | See who is waiting for an answer | "Is anyone waiting to hear from us?" |
| `chat` | Read one conversation | "What did the cake order person ask?" |
| `people` | See who asked for your link | "Who wanted the cake menu this week?" |

</details>

<details>
<summary><b>Check posting rules and options</b> <code>sprkly_get_post_options</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `check_draft` | Check a post before you schedule it | "Will this video pass TikTok's rules?" |
| `limits` | Look up posting limits | "How long can TikTok and YouTube captions be?" |
| `tiktok_privacy` | See your TikTok privacy choices | "Who can I let see my TikToks?" |
| `pinterest_boards` | See your Pinterest boards | "Show me the boards I can pin to." |
| `sounds` | Find a trending sound | "Find me a chill song for this Reel." |

</details>

<details>
<summary><b>Add a photo or video</b> <code>sprkly_add_media</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `link` | Save a photo or video from a link | "Grab the clip at my Drive link for later." |
| `upload` | Upload files from your computer | "Upload the 5 cake photos in my folder." |

</details>

<details>
<summary><b>See your calendar and saved items</b> <code>sprkly_get_planning</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `dates` | See your calendar days | "Anything big on our calendar in January?" |
| `calendars` | See your added calendars | "Which calendars did I hook up?" |
| `posting_times` | See your posting times | "When do my queued posts usually go out?" |
| `brand_voice` | Write in your brand voice | "Write a caption that sounds like us." |
| `hashtags` | Use your saved hashtags | "Pull up my coffee hashtags." |
| `account_groups` | See your account groups | "What's in my Cafe group?" |
| `media` | See your photos and videos | "Which videos did I upload lately?" |

</details>

<details>
<summary><b>Save your planning settings</b> <code>sprkly_save_planning</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `brand_voice` | Save your brand voice | "From now on: playful captions, no emojis." |
| `hashtags` | Save a set of hashtags | "Keep #coffee and #latteart as Coffee." |
| `account_group` | Group your accounts | "Bundle my Instagram and Facebook as Cafe." |
| `posting_times` | Set your posting times | "Make Instagram 9am, Monday to Friday only." |
| `goal_and_time_zone` | Set your weekly goal and time zone | "Let's aim for 5 posts a week." |
| `reminder` | Set your usual reminder | "Nudge me an hour before planned posts." |
| `competitor` | Start watching another account | "Keep an eye on the bakery next door." |
| `dates` | Put dates on your calendar | "Yes, mark 1 March as our spring sale." |
| `calendar_link` | Add a calendar by its link | "Yes, add our content calendar from its link." |

</details>

<details>
<summary><b>Check your account</b> <code>sprkly_get_account</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `summary` | Get a quick account check | "Give me the morning check on our account." |
| `accounts` | See your connected accounts | "Are Instagram and TikTok still linked?" |
| `profiles` | See where your agent can post | "Where can you post for me?" |
| `billing` | Check your plan and dates | "When does our plan run out?" |
| `shared_links` | See your shared schedule links | "Which schedule links have I shared?" |
| `weekly_emails` | See your weekly emails | "Who gets our Monday email?" |

</details>

<details>
<summary><b>See your auto replies</b> <code>sprkly_get_automations</code></summary>

| Action | What it does | Say this |
|---|---|---|
| `list` | See which auto replies are on | "What is replying for us right now?" |
| `one` | Read what an auto reply says | "Remind me what CAKE sends people." |
| `templates` | See the ready-made auto replies | "Can Instagram answer comments for us?" |
| `basics` | See your default DM reply | "If someone DMs "hiya", what do they get?" |
| `usage` | Check your auto reply limit | "How many people have we messaged this month?" |
| `export` | Save an auto reply as a template | "Can I copy CAKE to our other shop?" |

</details>

<details>
<summary><b>Set up or change an auto reply</b> <code>sprkly_save_automation</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `start` | Turn on an auto reply | "Yes, go live. CAKE gets our menu." |
| `change` | Change what an auto reply says | "Yes, use those new words for CAKE." |
| `import` | Check a shared reply template | "A friend sent me a reply. Is it any good?" |
| `basics` | Set your default DM reply | "Yes, make that our reply to other DMs." |

</details>

<details>
<summary><b>Pause or restart auto replies</b> <code>sprkly_switch_automation</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `pause` | Pause an auto reply | "Hold the CAKE reply, the oven broke." |
| `resume` | Turn an auto reply back on | "The oven is fixed. CAKE can reply again." |
| `archive` | Put an auto reply away | "File away the spring reply, we're done." |
| `restore` | Bring back an auto reply | "Spring is near. Get that old reply back." |
| `whole_account` | Stop all replies on one account | "Stop every auto reply, we're closed today." |

</details>

<details>
<summary><b>Sort your inbox</b> <code>sprkly_update_inbox</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `chat` | Take over a chat | "I'll answer this one myself." |
| `person` | Mark a person as a customer | "They bought the cake! Note that down." |
| `tag_people` | Tag a group of people | "Both of these are coming to tasting night." |

</details>

<details>
<summary><b>Hide, show or delete a comment</b> <code>sprkly_moderate_comment</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| - | Hide or delete a comment | "Yes, hide that spam one." |

</details>

<details>
<summary><b>Get the newest</b> <code>sprkly_refresh</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `posts` | Get your newest post numbers | "Pull the newest numbers, please." |
| `competitors` | Get rivals' newest numbers | "Can you look at the bakery again, right now?" |
| `inbox` | Check for new messages now | "A regular says she wrote. Can you look?" |

</details>

<details>
<summary><b>Share links and weekly emails</b> <code>sprkly_share</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `save_link` | Share your schedule by link | "Yes, give my designer a link to Instagram." |
| `stop_link` | Stop a shared link | "Cut off the old designer's link. I'm sure." |
| `save_email` | Set up a weekly email | "Email me our numbers every Monday." |
| `delete_email` | Delete a weekly email | "Yes, delete the email to our old partner." |

</details>

<details>
<summary><b>Create a Pinterest board</b> <code>sprkly_create_pinterest_board</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| - | Make a Pinterest board | "Yes, make a public board for Winter drinks." |

</details>

<details>
<summary><b>Make a checkout link</b> <code>sprkly_create_checkout_link</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| - | Get a link to buy a plan | "Yes, send me the link for Creator." |

</details>

<details>
<summary><b>Delete something</b> <code>sprkly_delete</code> ✏️</summary>

| Action | What it does | Say this |
|---|---|---|
| `post` | Delete a queued post | "Tuesday's post is old news. Yes, scrap it." |
| `idea` | Delete an idea | "Yes, delete the old summer sale idea." |
| `media` | Delete a photo or video | "That blurry photo? Delete it, I'm sure." |
| `hashtags` | Delete a hashtag set | "Summer's over. Yes, delete those hashtags." |
| `account_group` | Delete an account group | "I'm done with the Cafe group. Delete it." |
| `automation` | Delete an auto reply for good | "Yes, delete the old spring reply for good." |
| `competitor` | Stop watching an account | "Yes, take the bakery off my list for good." |
| `calendar` | Remove an added calendar | "That old work calendar can go. Remove it." |
| `account` | Disconnect an account | "Yes, unlink our old Threads account." |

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
