# Community Engage

AI-powered community engagement template for Claude Code. Helps founders and makers engage authentically across Reddit, Twitter/X, Product Hunt, Hacker News, IndieHackers, LinkedIn, and Discord.

## Requirements

- **[OpenOwl](https://openowl.dev)** - AI desktop automation MCP server. Gives your AI assistant the ability to see your screen, click, type, and interact with any app or browser. Required for automated engagement actions (opening tabs, navigating platforms, posting replies).
- **[Claude Code](https://claude.ai/claude-code)** or **[Codex CLI](https://github.com/openai/codex)** - AI coding assistant that runs the engagement skills. You need at least one installed.

```bash
# Install OpenOwl
npm install -g openowl

# Install Claude Code (recommended)
npm install -g @anthropic-ai/claude-code

# Or install Codex CLI
npm install -g @openai/codex
```

## Quick Start

```bash
# 1. Clone this repo
git clone https://github.com/mihir-kanzariya/community-engage.git
cd community-engage

# 2. Edit context.md with your product details
# Fill in your product name, target audience, relevant communities, etc.

# 3. Open Claude Code
claude

# 4. Run an engagement skill
/engage-reddit    # Find and reply to relevant Reddit posts
/engage-twitter   # Reply to tweets, draft threads
/engage-ph        # Comment on Product Hunt launches
/engage-hn        # Comment on Hacker News posts
/engage-ih        # Engage on IndieHackers
/engage-linkedin  # Comment on LinkedIn posts, write posts
/engage-discord   # Engage in Discord communities
/engage-all       # Full engagement session across all platforms
```

## What's Inside

```
community-engage/
├── CLAUDE.md                    # Main instructions + golden rules
├── context.md                   # Your product context (edit this!)
├── reddit/platform.md           # Reddit rules, tone, examples
├── twitter/platform.md          # Twitter/X strategy + algorithm tips
├── producthunt/platform.md      # PH launch + commenting guide
├── hackernews/platform.md       # HN technical engagement guide
├── indiehackers/platform.md     # IH community engagement
├── linkedin/platform.md         # LinkedIn posting + commenting
├── discord/platform.md          # Discord community engagement
└── .claude/skills/              # Installable Claude Code skills
    ├── engage-reddit.md
    ├── engage-twitter.md
    ├── engage-ph.md
    ├── engage-hn.md
    ├── engage-ih.md
    ├── engage-linkedin.md
    ├── engage-discord.md
    └── engage-all.md
```

## Golden Rules

1. **Be human first.** Every comment should sound like it came from a thoughtful person.
2. **Never use em dashes.** They're the #1 AI writing tell.
3. **Vary everything.** Length, tone, structure. Real humans are inconsistent.
4. **90/10 rule.** 90% genuine value, 10% (max) product mentions.
5. **Match platform culture.** Reddit is skeptical, HN is technical, PH is supportive.
6. **Read before you write.** Always read the full context before replying.

## Platform Coverage

| Platform | Actions | Key Rule |
|----------|---------|----------|
| Reddit | Reply, upvote, post | 90/10 rule, build karma first |
| Twitter/X | Reply, like, repost, thread | 70/30 (70% replies, 30% posts) |
| Product Hunt | Comment, upvote | Never ask for upvotes |
| Hacker News | Comment, submit | Technical depth or don't comment |
| IndieHackers | Comment, post | Share real numbers |
| LinkedIn | Comment, post, connect | 15+ word comments for algorithm |
| Discord | Reply, react, share | Lurk first, help second |

## How It Works

1. You edit `context.md` with your product details
2. You run a skill (e.g., `/engage-reddit`)
3. The agent searches for relevant content across the platform
4. It drafts authentic, platform-appropriate replies
5. You review, edit, and post manually

The agent never posts automatically. You always review first.

## License

MIT
