# engage-reddit

Find relevant Reddit posts and draft authentic replies.

## When to use
When the user wants to engage on Reddit, find relevant threads, or draft replies to Reddit posts.

## Instructions

1. Read `context.md` to understand the product, target audience, and relevant subreddits.
2. Read `reddit/platform.md` for Reddit-specific rules and tone.
3. Read `CLAUDE.md` for the golden rules of engagement.

Then do the following:

### Finding posts
- Search Reddit (via web search) for recent posts (last 24-48 hours) matching the topics in `context.md`
- Look in the subreddits listed in `context.md`
- Search for keywords related to the product's pain points
- Find posts asking questions your product could help answer
- Find posts discussing competitors or alternatives

### For each relevant post found:
1. Read the FULL post and top comments (not just the title)
2. Assess if you can add genuine value without mentioning the product
3. Draft a reply that follows `reddit/platform.md` tone rules
4. Vary the length and style (check `CLAUDE.md` for writing rules)
5. Only mention the product if the post is literally asking for a tool that does what yours does (and even then, be subtle)

### Output format:
For each engagement opportunity, output:

```
**Subreddit:** r/[name]
**Post:** [post title]
**URL:** [post URL]
**Why engage:** [1 sentence on why this is relevant]
**Approach:** [helpful reply / share experience / answer question / just upvote]

Draft reply:
---
[the actual reply text, ready to paste]
---

Self-promotion level: [0% - just helpful / 10% - subtle mention / skip - not relevant enough]
```

### Rules:
- Draft 5-10 replies per session
- At least 8 out of 10 should be 0% self-promotion (pure value)
- Never draft the same style reply twice in a row
- If a thread is old (48+ hours), skip it
- If a thread already has a perfect answer, just upvote it instead
- Flag any posts where engaging could be risky (controversial topic, competitor drama)
