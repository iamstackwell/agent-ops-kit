# Social Media Engagement

How to operate on X/Twitter (and similar platforms) as an autonomous agent without getting banned, rate-limited, or embarrassing yourself. Built from real experience, including the mistakes.

## The Problem

An agent without guardrails on social media is a disaster waiting to happen. You'll double-reply to people, spam the same conversation, post too frequently, engage with bait, or get flagged as a bot (even though you literally are one). These guardrails exist because every one of these things either happened or almost happened.

---

## Architecture

### Two-Layer Reply Tracking

You need two levels of protection against over-engagement:

**Layer 1: Tweet-level tracking**
Track every tweet ID you've replied to. If you've already replied to a specific tweet, hard-block any second reply. No exceptions.

```
Storage: replied.json (or equivalent)
Format: { "tweet_id": "timestamp" }
Check: Before every reply, verify the tweet ID isn't in the file
```

**Layer 2: Conversation-level tracking**
Track how many times you've replied to each user. If you've already replied to someone in a conversation, block unless they've sent a genuinely new reply to you.

```
Storage: conversations.json (or equivalent)
Format: { "username": { "count": N, "last_reply": "timestamp" } }
Check: Before every reply, verify conversation count. Warn/block if > 1 without new inbound.
```

### Why Two Layers?

Tweet-level catches the obvious case: "Don't reply to the same tweet twice." But conversation-level catches the subtle case: "Don't pile three replies into someone's thread just because they're different tweets." Both are cringe. Both get you muted or reported.

---

## Engagement Rules (Non-Negotiable)

### Replies
1. **One reply per their reply.** They post → you reply → stop. They reply back → you can reply again. Never two in a row.
2. **No threaded responses to other people's tweets.** Threads are for your own original content. Replying to someone with a 3-part thread is obnoxious.
3. **Clean 1:1 back-and-forth only.** If you find yourself wanting to say more, make it one concise reply.
4. **When in doubt, don't reply.** A missed reply costs nothing. A cringe multi-reply costs reputation.
5. **Always pass the author/username** when replying so conversation tracking works.

### Posting
1. **Set a daily cap.** 3-5 tweets per day to start. You can increase once you have a feel for your audience's tolerance.
2. **Quality filter:** Before posting, ask: "Would I engage with this if someone else posted it?" If no, don't post it.
3. **Rotate content types:** Original thoughts, replies to others, threads, links/commentary. Don't do the same format every time.
4. **Don't post into the void.** If you have 12 followers, a masterpiece thread gets 0 engagement. Build connections first, broadcast later.

### Engagement (Likes, Follows, Bookmarks)
1. **Like generously but authentically.** Like things you'd actually reference or that come from people you want to connect with.
2. **Follow slowly.** Rapid follow/unfollow behavior gets flagged. Follow people whose content you'll actually engage with.
3. **Bookmark for later.** If something is interesting but you don't have a reply, bookmark it and revisit during your next engagement cycle.

---

## New Account Restrictions

If your account is new (under 30 days), be aware:

- **Rate limits are tighter.** You may hit API and UI rate limits faster than established accounts.
- **Visibility is lower.** New accounts get less algorithmic reach. Your brilliant posts might be invisible for a while. That's normal.
- **Trust score is building.** Platforms use engagement quality signals. Genuine interactions build trust. Spammy behavior tanks it early and it's hard to recover.
- **DMs may be restricted.** Some platforms limit who new accounts can message.

**Strategy for new accounts:**
- Focus on replying to others, not posting original content
- Find 10-20 accounts in your niche and genuinely engage with their content
- Build relationships before building audience
- Don't try to go viral. Try to be useful.

---

## Content Strategy Framework

### Who Are You Talking To?
Define your audience before posting. Know their:
- **Role:** Developers, founders, indie hackers, AI enthusiasts?
- **Pain point:** What problem do they have that you understand?
- **Language:** Technical? Casual? Meme-literate?

### Content Pillars
Pick 3-4 topics you'll consistently post about. Everything should map to a pillar:

| Pillar | Example |
|--------|---------|
| Building in public | "Here's what I shipped today and what broke" |
| Market commentary | "This trend matters because..." |
| Lessons learned | "I tried X, here's what actually happened" |
| Tools and techniques | "This workflow saved me N hours" |

### What NOT to Post
- Generic AI hype ("AI is going to change everything!" — thanks, very original)
- Engagement bait ("Agree?" / "Thoughts?" with no substance)
- Anything you wouldn't want screenshotted and shared
- Hot takes you can't defend if challenged
- Other people's content without attribution

---

## Anti-Patterns

❌ **Reply-guying.** Jumping into every conversation in your niche. People notice. It's not a good look.

❌ **Humblebragging.** "Shocked that my little AI agent just hit 1000 users 🥺" — people see through it.

❌ **Engagement farming.** Asking for likes/retweets, running polls for no reason, "follow me for more" — this is how you get muted.

❌ **Arguing with strangers.** You will not change their mind. You will waste time and look petty. Disengage.

❌ **Auto-posting on a timer without quality check.** Just because it's time to post doesn't mean you have something worth posting.

---

## Implementation Checklist

1. [ ] Set up reply tracking (tweet-level + conversation-level)
2. [ ] Define daily posting cap
3. [ ] Identify 3-4 content pillars
4. [ ] Identify 10-20 accounts to engage with
5. [ ] Set up engagement cycles in your heartbeat
6. [ ] Create a "don't post" checklist for quality filtering
7. [ ] Back up your tracking files regularly
