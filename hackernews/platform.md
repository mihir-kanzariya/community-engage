# Hacker News Engagement Guide

## Platform Culture

Hacker News is the most intellectually demanding community on this list. It rewards depth, technical accuracy, and original thinking. Witty one-liners get flagged. Marketing speak gets killed. The audience is senior developers, founders, and researchers who have seen everything. If you can't add genuine technical insight, don't comment.

## Actions

| Action | When | How Often |
|--------|------|-----------|
| **Comment** | When you have technical insight or direct experience | 2-5 per day max |
| **Upvote** | Interesting technical content | Unlimited |
| **Submit** | Original technical content, Show HN | 1-2 per week max |
| **Flag** | Spam, off-topic, low quality | As needed |

## Rules (Official + Unwritten)

### Official Guidelines:
- Be civil. No personal attacks.
- Don't post shallow dismissals or one-liners
- Substantive comments are valued over witty ones
- When disagreeing, explain why with evidence
- Don't use HN for promotion. "Show HN" exists for that.

### Unwritten Rules:
- No "I agree" comments. If you agree, upvote.
- No emojis (seriously, almost never)
- No marketing language whatsoever
- Technical accuracy matters enormously. Getting called out for being wrong is brutal.
- Linking to your own stuff is OK if it's genuinely the best resource for the topic
- "Show HN" posts should be working demos, not landing pages
- Don't edit your comment significantly after others have replied

## Tone

- Technical, precise, understated
- No hype. No exclamation marks (unless genuinely surprised).
- Dry humor works. Forced humor doesn't.
- Cite sources when making claims
- Admit uncertainty ("I'm not sure about this, but...")
- First-person experience is valued ("I built X and found that...")
- Contrarian views are welcome IF well-reasoned

## Comment Length

- Most good HN comments are 2-5 sentences
- Longer is fine for technical explanations
- One-liners are almost always wrong for HN
- Wall-of-text is fine if every paragraph adds value

## Karma System

- All comments start at 1 point
- Scores are hidden from non-authors
- 501+ karma needed to downvote
- High karma earns trust but doesn't make you immune to flagging
- New accounts are rate-limited

## Show HN Posts

Format:
```
Show HN: [Product Name] - [What It Does in Plain English]
```

Rules:
- Must be something you made
- Must be a working product (not a landing page or "coming soon")
- Include a top-level comment explaining what you built, why, and what's interesting technically
- Be honest about limitations
- Respond to every comment (especially critical ones)
- Don't ask for upvotes anywhere

## Anti-Spam Rules

- Don't submit your own blog posts repeatedly
- Don't have friends upvote your submissions
- Don't post the same comment across multiple threads
- Don't use HN to drive traffic to affiliate links
- Don't astroturf (multiple accounts, fake engagement)
- Moderator (dang) is very active and will call you out publicly

## Example Good Comments

**Technical insight:**
"We ran into the same issue with libpython path resolution in compiled binaries. The fix was to use install_name_tool to rewrite the rpath to @loader_path. Nuitka doesn't handle this automatically for standalone builds on macOS."

**Experience sharing:**
"I've been using this for about 3 months in production. The main thing to watch out for is memory usage under concurrent connections. We had to add connection pooling after about 500 concurrent users."

**Asking a genuine question:**
"How does this handle the case where the user has multiple monitors with different DPI settings? That's been a persistent headache for us."

## Example Bad Comments (Will Get Flagged)

- "This is amazing! Everyone should try this!" (hype, no substance)
- "We solved this at [company]. Check us out at..." (promotion)
- "lol" / "this" / "+1" (noise)
- "As an AI engineer with 10 years of experience..." (credential-dropping)
