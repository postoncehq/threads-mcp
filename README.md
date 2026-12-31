<p align="center"><img src=".github/cover.png" alt="Threads MCP server for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

# Threads MCP Server

Threads MCP server for Claude, ChatGPT, Cursor and Codex. Your AI agent can write, publish and schedule Threads posts with text, images, video or carousels on your Threads profile through Threads' official API. There's no scraping, no browser automation and no Threads developer app to set up.

It runs on [PostOnce](https://postonce.to?utm_source=github&utm_campaign=threads-mcp)'s hosted MCP server and comes with Threads skills, so your agent writes posts that sound like Threads, not a press release, before it posts one.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=threads-mcp)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=threads-mcp) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=threads-mcp) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=threads-mcp) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=threads-mcp) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=threads-mcp) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=threads-mcp) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=threads-mcp) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=threads-mcp) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=threads-mcp) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=threads-mcp) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=threads-mcp)

```
You:    Rewrite my LinkedIn post from this morning for Threads and schedule it
        for 6pm.
Claude: Rewrote it with the threads-crosspost-adapter skill: 280 characters,
        one opinion, a question at the end. Scheduled on PostOnce for 6:00 PM
        on @maya.builds.
```

Full setup guide with examples: [postonce.to/mcp/threads](https://postonce.to/mcp/threads?utm_source=github&utm_campaign=threads-mcp)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## What you can do

| Ask your agent to | How it works |
| --- | --- |
| Publish a text post now (up to 500 characters) | `create_post` on your connected Threads account |
| Schedule a post for later | `create_post` with `publish_at` |
| Post an image or a video (up to 5 minutes) | `create_upload_url`, upload, then `create_post` with `media` |
| Post a carousel (up to 10 images and videos, mixed) | Upload each file, then pass them in order as `media` |
| Save a draft to finish later | `create_draft` |
| Check whether a post went out, and get its URL | `get_post` |
| Change or cancel a scheduled post | `update_post`, `cancel_post` |
| Post the same thing to Threads and other platforms | Add more targets to `create_post` (Instagram, X, LinkedIn, Bluesky, Facebook, TikTok, YouTube, Pinterest) |

Images are JPEG or PNG up to 8 MB; videos are MP4 or MOV up to 1 GB. Text over 500 characters is cut off, so keep each post within the limit.

Not supported: replying to other people's posts, polls, quote posts, topic tags, GIFs, analytics, reading or replying to comments, DMs, and editing or deleting posts that are already live. For a multi-post thread, `create_post` publishes the first post and then up to 25 more parts in `comments`, in order.

## What the server's tools can do

This plugin is made by [PostOnce](https://postonce.to?utm_source=github&utm_campaign=threads-mcp), not by Threads. The PostOnce MCP server it connects to (`https://postonce.to/mcp`) has tools that publish, change and delete things in your name. Your agent uses them only when you ask:

- **Publish and schedule:** `create_post` publishes a post now, or at a time you set, on the social accounts you choose. It can also publish the next parts of a thread under that post. `publish_post` publishes an already scheduled post right away.
- **Change or cancel:** `update_post` changes a scheduled post before it goes out. `cancel_post` cancels a scheduled post, and any follow-up comments that haven't gone out yet.
- **Save drafts and upload media:** `create_draft` saves a draft without publishing it, and `update_draft` edits, archives or restores it. `create_upload_url` creates a link for uploading a photo or video; uploaded files get a public URL so the platforms can fetch them.
- **Automate:** `create_workflow` sets up automatic crossposting, so new posts on one account are published to the others without asking each time. `update_workflow` changes, pauses or restarts it. `delete_workflow` deletes it, along with any posts it had queued.
- **Change access:** `connect_account` gives you a link to connect a social account, which you approve in your own browser. `delete_account` disconnects a social account from PostOnce and clears its saved sign-in. Posts already published stay on the platform.

The other tools only read: accounts, brands, posts, drafts, media, workflows and analytics. The server can't send direct messages, make payments, or edit or delete posts that are already live on a platform.

## Setup (about a minute)

You need a [PostOnce account](https://postonce.to?utm_source=github&utm_campaign=threads-mcp) (free for 7 days, no card) with your Threads profile connected.

**Claude (claude.ai and desktop) and ChatGPT:** add a custom connector with the URL below and sign in with PostOnce. No API key.

```
https://postonce.to/mcp
```

Step-by-step: [Claude](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=threads-mcp) · [ChatGPT](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=threads-mcp)

**Claude Code:** install the plugin. It adds the MCP connection and the skills together, and the first time it connects your browser opens to sign in with PostOnce. No API key.

**Cursor:** install the plugin, then click **Connect** next to `postonce` in Cursor's MCP settings and sign in with PostOnce. No API key.

**Codex:** install the plugin, then run `codex mcp login postonce` and sign in with PostOnce in the browser. No API key.

```bash
# Claude Code
claude plugin marketplace add postoncehq/plugins
claude plugin install threads-mcp@postoncehq
```

Step-by-step: [Claude Code](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=threads-mcp) · [Codex](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=threads-mcp) · [Cursor](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=threads-mcp)

**Any other MCP client:** point it at `https://postonce.to/mcp` (Streamable HTTP) and sign in with PostOnce when it asks. Clients without OAuth can send the header `Authorization: Bearer <your PostOnce API key>` instead (API keys are in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=threads-mcp) and need a paid plan).

## Skills included

| Skill | What it does |
| --- | --- |
| [`threads-post-writer`](skills/threads-post-writer/SKILL.md) | Writes Threads posts people reply to: conversational, one idea, under 500 characters, with an easy question to answer. |
| [`threads-crosspost-adapter`](skills/threads-crosspost-adapter/SKILL.md) | Rewrites an X, LinkedIn or Instagram post into a Threads-native post instead of pasting the same text everywhere. |
| [`threads-bio-generator`](skills/threads-bio-generator/SKILL.md) | Writes 150-character Threads bio options for you to paste into the app. |
| [`threads-content-calendar`](skills/threads-content-calendar/SKILL.md) | Plans 1 to 4 weeks of Threads posts from your goals or a source you want to repurpose, then schedules them. |
| [`postonce`](skills/postonce/SKILL.md) | Publishing workflow: pick the right account, upload media, schedule, and confirm the post actually went live. |

## FAQ

**Does Threads have an official MCP server?**
This server uses Threads' official API through PostOnce. You connect your profile once with Meta's own login, and your agent publishes through that connection.

**Can Claude post to Threads?**
Yes, once it's connected to an MCP server that can publish, like this one. Claude writes the post, then calls `create_post`.

**Is it safe for my Threads account?**
Yes. Posts go through Threads' official API with the permissions you grant when you connect. There's no scraping and no browser session, and you can revoke access any time.

**Can it post a multi-post thread or reply to posts?**
It can publish your own multi-post thread: the first post plus up to 25 more parts, each up to 500 characters. It can't reply to other people's posts or make polls.

**Do I need a Threads developer app or API approval?**
No. PostOnce holds the Threads API access; you just connect your profile.

**Is it free?**
The skills and this repo are free and MIT-licensed. Publishing runs through a PostOnce account, which you can try free for 7 days without entering a card. After that, see [pricing](https://postonce.to/pricing?utm_source=github&utm_campaign=threads-mcp).

## Data and privacy

- The posts, captions and media you ask your agent to publish are sent to PostOnce and on to the platforms you choose. Nothing is published unless you ask for it, or you set up a workflow that crossposts automatically.
- Media files you upload go straight to PostOnce's file storage through a short-lived signed upload link, then publish from there. Uploaded media is publicly reachable so the platforms can fetch it.
- PostOnce stores your posts, media and connected account names so it can schedule them and show your publishing history. You can disconnect accounts and revoke access at any time in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=threads-mcp).
- The skills themselves run in your agent and send nothing anywhere else.

Full details: [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=threads-mcp) · [terms](https://postonce.to/tos?utm_source=github&utm_campaign=threads-mcp).

## Other platforms

The same connection posts everywhere PostOnce supports. Platform repos with their own skills:
[LinkedIn MCP](https://github.com/postoncehq/linkedin-mcp) · [Instagram MCP](https://github.com/postoncehq/instagram-mcp) · [TikTok MCP](https://github.com/postoncehq/tiktok-mcp) · [YouTube MCP](https://github.com/postoncehq/youtube-mcp) · [Facebook MCP](https://github.com/postoncehq/facebook-mcp) · [X (Twitter) MCP](https://github.com/postoncehq/x-mcp) · [Bluesky MCP](https://github.com/postoncehq/bluesky-mcp) · [Pinterest MCP](https://github.com/postoncehq/pinterest-mcp)

## License

MIT. See [LICENSE](LICENSE).
