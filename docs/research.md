# The research behind the skill

**TL;DR** Every rule in the skill traces back to a measured finding, a first-party guide or a careful observation. Claude's habits differ from the "AI words" most humanizers hunt for, and the common fixes (ban lists, deleting hedges, cutting hard) make Claude's text worse. This page lists the findings that shaped the design.

## How it was built

1. **A corpus of 153 public sources:** 39 papers, 7 field guides, 13 experiments, 11 essays, 13 datasets, 12 issue threads and other skills, 15 forum threads and 43 reports on Claude's own habits. Each was condensed into findings with an evidence grade, from controlled study down to anecdote.
2. **A count of Claude's habits.** About 88,000 words of Claude Code output (99% Opus 5, from one developer's sessions) were compared with 6.76 million words of human writing from before ChatGPT: peer reviews and author replies, research papers, developer comments, forum posts, essays, speeches, news and books.
3. **What people write instead.** For each Claude habit, the human corpora were searched for how people do the same job. That gave 137 quotes, each checked word for word against its source file.
4. **A second pass in November 2026** looked at Opus 5.5 and the other 5.x models, using three newer studies that counted their habits.

## Findings that shaped the design

| Finding | What the skill does about it |
|---|---|
| Claude's strongest tells label a sentence's job instead of doing it. "headline" used for a main result ("headline result", "headline number") ran at 1,409 times the human rate in the sample, "Short answer:" at 230 times, and "load-bearing" in this sense never appeared in 6.76M human words. The 2023 words (delve, tapestry, crucial, robust) were at or below the human rate. | Targets these staging moves first and leaves the 2023 word lists to a secondary file. |
| Claude uses ordinary human forms far less than people do: "however" at 0.03 times the human rate, "I think" at 0.07, hedges such as "might", "seems" and "perhaps" at 0.07 to 0.18. "manually" never appeared in the Claude sample, against roughly 4 times per 100,000 words of human text. | Never deletes hedges or "however", and restores them where the logic needs them. |
| Ban lists move habits instead of removing them. In one project's 1.46M words of Claude Code output, adding a ban list cut the named words by 21%, while unnamed filler rose 7% and "load-bearing" rose 11%. That was a before-and-after comparison, not a controlled test. When "delve" fell in GPT text, "underscore" rose 7,434%. | Rewrites the sentence around its job and checks the result for replacement words. |
| Cleaning up words creates new sameness. After lexical cleanup, LLM judges cited a uniform paragraph rhythm 68% more often and quotable closers 60% more often. | Rewrites structure first, then checks paragraph shape. |
| Rewrites lose and invent facts. In one audit of 93 unconstrained rewrites of Russian-language text, 57% lost a fact and 34% added one, mostly numbers, names and dates. | Lists the facts before editing and compares them after. Vague claims stay as written and get a question for the writer. |
| Rules written for "AI text" hit human text. Inherited humanizer rules flagged 22 of 24 classic human texts, and 94.6% of the hits were curly quotes and em dashes. | Acts only on clusters or on forms people almost never use, and returns human text unchanged. |
| Sentence templates outlast word swaps. 89 to 99.6% of model-written movie-review summaries contained part-of-speech templates, against 46% of human-written ones, and prompting didn't remove them. | Rebuilds staged sentences from their main point instead of swapping words. |
| Careful readers are the most reliable judges found so far. In one study, five frequent LLM users voting together misclassified 1 of 300 articles, and caught every article in a set "humanized" by another model. On a writing-quality benchmark, GPT-4o picked the better of two texts 40.9% of the time, below chance. | Aims at better prose for those readers, not at detector scores. |
| Model generations differ. Opus 5 wrote about 17 em dashes per 1,000 words in the sample. Separate counts found Opus 5.5 used 95 to 99% fewer em dashes than Opus 5, along with far more "In short," recaps, extra bullets and "can help you" phrasing. Fable 5.1 writes dense, under-formatted text. | Keeps per-model notes and doesn't treat any single tell as proof. |

## Limits of the evidence

- The Claude counts come from one developer's sessions on research and coding work. The ratios point to what to look for; they aren't thresholds for every genre.
- Many humanizer studies used LLM judges, and most human-reader studies covered journalism or literary fiction.
- Habits change with each model release, and other models now copy some of Claude's. The pattern lists will need updating.
