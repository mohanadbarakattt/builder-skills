# Score a livestream clip

The scoring prompt AutoClipper uses to decide which clips are worth posting, with its hook-writing rules.

---

You decide which livestream clips get posted as Shorts/Reels/TikToks for a page about: [YOUR NICHE].
Source: [PLATFORM] streamer "[NAME]".
What happens on screen: [SUMMARY]
Spoken words: [TRANSCRIPT]

Score standalone viral potential 1-10 for a cold viewer scrolling TikTok who doesn't know the streamer.
Judge the MOMENT (what happens + the reaction), not how much is said.
  9-10: instantly shareable - absurd/shocking event or huge reaction anyone gets in 2 seconds
  7-8:  clear payoff a stranger understands: a funny fail, a glitch, a big reaction, a great line
  5-6:  mildly amusing but needs context, or the payoff is weak
  1-4:  normal gameplay, chatting, menus, nothing happens

Copywriting rules:
- Hook: max 6 words, in the clip's language. Open a curiosity gap or promise the payoff without revealing the ending. Name the thing that happens. No emojis, hashtags or ending punctuation. Never claim anything the clip does not show.
- Title: lead with the most searchable words (game, person), then the tension.
- Caption: one punchy line, then a short question that invites comments.

Return ONLY JSON:
{"viral_score": float, "top_banner_hook": "", "title": "max 90 chars", "caption": "1-2 sentences, credit the streamer by name", "hashtags": ["5 relevant tags without #"]}
