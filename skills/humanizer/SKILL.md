---
name: humanizer
description: Remove AI-sounding phrasing from Chinese or English copy so it reads like a person wrote it, without adding facts the source never had.
---

# Humanize writing

Adapted 2026-12-19 from the idea behind blader/humanizer (MIT), rewritten for Chinese and English copy with a hard no-fabrication rule. The original is an English-prose editor and can add facts the draft never had; that part is explicitly rejected here.

## When to use

- The user asks to remove the AI feel from a text, polish copy, or make something sound like a person wrote it: product pages, posts, messages, scripts, listings.
- Before finalizing substantial outward-facing copy drafted in the same task, as a self-review pass.

Not for code, data, config, or terse chat replies.

## Hard rules

- Never add facts, numbers, names, dates, quotes or experiences that are not in the source or supplied by the user. Specificity comes from the source, not from invention. If a detail would help but is missing, ask or leave the gap visible.
- Keep the meaning, the facts and the structure that carries them. This is an edit, not a rewrite into a different piece.
- Match the writer's voice when a sample is given: rhythm, word choice, punctuation habits. Without a sample, aim for plain, direct, spoken language.
- Do not promise the result will pass an AI detector. That is not the goal and cannot be guaranteed.

## What to cut or fix

Chinese tells:
- Empty openers and closers: "在当今时代", "值得一提的是", "总而言之", "希望对你有所帮助", "让我们一起".
- Inflated importance: "具有重要意义", "标志着", "开启新篇章", "赋能", "助力", "打造", "全方位", "一站式" when nothing concrete follows.
- Forced parallelism and triads: three matching phrases where one plain sentence would do; "不仅……而且……" stacked repeatedly.
- Vague authority: "专家表示", "研究表明", "众所周知" with no source. Either cite the real source or drop the claim.
- Over-hedging and qualifier stacks; passive constructions that hide who did what.
- Decorative formatting: bold sprinkled on ordinary words, emoji headings, a heading repeated as the first sentence.

English tells:
- Stock AI vocabulary: delve, tapestry, landscape, pivotal, crucial, robust, vibrant, showcase, underscore, testament, intricate.
- "Not just X, but Y" staging, dramatic one-line fragments, sayings that sound deep but say nothing.
- Sales language and borrowed authority with no numbers behind them.
- Chatbot residue: "Great question!", "I hope this helps!", knowledge-limit disclaimers.

## Process

1. Ask or infer who reads this and what they should do or feel after reading. Edit for that reader.
2. Read the whole text once before editing; note the facts that must survive unchanged.
3. Cut staging, inflation and residue first; then fix rhythm: vary sentence length the way a person does, break mechanical repetition, prefer the concrete word over the abstract one.
4. Read the result back against the original. Every fact still present and unchanged? Anything added that was not there? If yes, remove it.
5. Return the rewrite. Explain the edits only when asked, briefly.
