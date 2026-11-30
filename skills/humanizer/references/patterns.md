# Claude pattern catalog

This catalog is the diagnostic list. It is grouped by the job a sentence is trying to do, because the fix depends on the job, not on the word. Each entry gives the forms Claude uses, when to act, the fix, and what to leave alone.

Tiers:
- **DENY**: rewrite on sight, unless the entry's stated exception applies. There are seven, and SKILL.md lists them.
- **WATCH**: act only when the entry's condition holds, or when two or more families share a paragraph.
- **NOTE**: counts toward a cluster, but never triggers an edit alone.

The rates quoted below come from one user's Opus 5 chats about research and coding (about 88,000 words), compared with pre-2022 human writing. Treat them as signs of what to look for, not as thresholds that hold for every genre or model.

In the fixes, text in [square brackets] marks a detail that has to come from the source text or the user. If the source doesn't have it, cut or narrow the sentence instead of inventing the detail.

## Contents

1. Announcing and labeling
2. Asserting importance
3. Staging candor and certainty
4. Narrating framing and stance
5. Narrating process and status
6. Concession, correction, confession, praise
7. Caveats
8. Contrast frames
9. Endings
10. Counting
11. Marked words and metaphor
12. Sentence shapes
13. Punctuation and formatting
14. Documents and code comments

---

## 1. Announcing and labeling

**The job:** telling the reader what the next sentence is (the result, a warning, the key point) instead of saying it. People usually just state the result and let the reader see it is the main one. When they do label something, they use a plain form once: "we show that", "note that", "the problem is that".

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| DENY | "headline" + result / number / claim / finding | On sight. Leave real headlines and economic terms ("headline inflation"). |
| DENY | "worth stating plainly", "worth naming", "worth being precise about" | On sight. |
| WATCH | "the headline" or "The headline:" for the writer's own finding | When it labels the writer's own finding. |
| WATCH | "worth noting", "worth flagging", "worth mentioning", "worth knowing" | When it opens a sentence or a trailing coda. One "it is worth noting that" in a long academic document is fine. |
| WATCH | "the trap"; "the catch", "the upshot", "the kicker", "the useful part" | Always for "the trap". For the others, only when used as a colon or fragment reveal. |
| WATCH | Label-colon reveals in running prose: "Short answer:", "Bottom line:", "One thing to check:", "Here's the mechanism:" | In running prose. Field labels in structured documents (Summary:, Q:/A:) are fine. |
| WATCH | Sentences about the reply's own shape: "Stepping back", "Put differently", "Here's where I come down" | When the sentence says nothing beyond the frame. |
| WATCH | Reasoning leaks: "I want to be precise about my own role here" | Say the precise thing. |
| WATCH | Clefts that delay the noun: "X is what makes Y", "What changed is…" | Two or more per page. |
| WATCH | Coy or verdict headings: "The Trap", "The Core Issue" | Headings should name the topic. |
| NOTE | Self-ranking: "the key insight", "the real fix", "the single most important"; "Here's the thing"; "Latency is the problem here."; bold "One sentence:" leads | Cluster weight only. |
| NOTE | Summary nouns pointing back at the last sentence: "That combination…", "That distinction…", "That gap…" | Cluster weight only; "this approach" and similar are ordinary English. |

**Fix:** delete the frame and state the content.

**Examples**
- "Short answer: no." → "No."
- "the headline result is that caching halves latency" → "caching halves latency"
- "It is worth stating plainly that the gain is within noise." → "The gain is within noise."
- "The trap was in app/test/index.js." → "The problem is in app/test/index.js."
- "Wall clock rather than an iteration count is what makes the budget shareable." → "The budget uses wall-clock time, so it can be shared across machines."
- A human writer does it this way: "In short, our model is simpler yet more accurate and stable than Faster R-CNN."

## 2. Asserting importance

**The job:** telling the reader something matters. People show importance by saying what depends on the thing, or what breaks without it. In 6.76M words of pre-2022 human text, "load-bearing" was never used this way.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| DENY | "load-bearing" applied to a claim, step, test, word or assumption | On sight. Leave physical structures (walls, beams). |
| DENY | "carries the argument / paper / weight / claim", "earns its keep / its place" | When the subject is text, an idea, a claim, a dataset or a result. |
| WATCH | "carries" (verb), "does the heavy lifting", "is doing real work" | When the carrier is an idea or a sentence. Keep literal uses ("the header carries a hash", "carried out"). |
| WATCH | "That matters.", "this matters because", "the distinction matters" | When it stands as its own sentence or clause. "What matters is whether [concrete X]" is fine. |
| WATCH | "seam", "hinge", "spine", "crux", "wedge", "lever" for where an argument turns | Outside code, or when clustered. "Seam" is a real testing term. |

**Fix:** state the dependency, or cut the claim that it matters.

**Watch for displacement:** "the crux" and "the spine" often appear as replacements after "load-bearing" is removed.

**Examples**
- "a claim that is both true and load-bearing" → "a true claim that [the result] depends on"
- "The clamp is load-bearing." → "The clamp handles [the cases it handles]."
- "the section that carries the argument" → "the section with the proof"
- "And that matters." → delete it, or state the consequence the source gives.
- A human writer does it this way: "Without this, we cannot guarantee the validity of the bounds in Theorem 1 and 2."

## 3. Staging candor and certainty

**The job:** signaling sincerity or confidence instead of showing it. People who are unsure say so ("I don't know", "probably"), and Claude does this far less often than they do. People who are sure give the reason.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| DENY | Candor labels: "the honest answer", "the honest version", "Honest caveat:", "to be candid", "I want to be straight with you" | On sight, when the writer applies it to its own answer, number or take. "straight" is a known successor, so check for it after fixing "honest". |
| WATCH | "genuinely" + adjective or state ("genuinely ambiguous") | When it intensifies an adjective or state, or when there are two or more sincerity markers (genuinely, honest X, truly, really) in about 500 words. Keep it when it describes someone's sincerity ("people genuinely cared"). |
| WATCH | "quietly", "silently" | When the adverb carries the claim and no log, error or observation is shown, or when there are two or more drama adverbs in a paragraph. Keep "silently" for documented software behavior that emits no error. |
| WATCH | "plainly", "outright", "structurally" | Clusters only. |
| WATCH | "by construction", "falls out of", "not optional", "reads as" | Outside proofs. Keep "by construction" when a construction was actually given. |
| WATCH | ", full stop." and "Period." used for emphasis | Delete. |

**Fix:** delete the label or intensifier. Where the writer is sure, give the reason the source gives. Where the writer is unsure, say so.

**Keep:** "honestly" and "frankly" as plain adverbs.

**Examples**
- "the honest answer is that the excluded count is zero" → "the excluded count is zero"
- "Honest caveat: n=12." → "This rests on 12 examples."
- "genuinely blind" → "blind"
- "is structurally wrong" → "is wrong because [reason from the source]"
- "was being silently ignored" → "was ignored, and nothing was logged" (only if the source shows nothing was logged)

## 4. Narrating framing and stance

**The job:** talking about how something will be worded, or where the writer stands, instead of doing it.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | "I'll describe it as X rather than Y", "we will frame this as" | Rewrite unless a reader challenged the term. In that case, justify it once, with a reason. |
| WATCH | "reframe", "reframed", "reframing" meaning reworded or rescoped | Rewrite. Keep when framing is itself the topic. |
| WATCH | Reframing the user's question: "The question assumes…", "Better posed:", "That's the reframe" | When the question can be answered as asked. Answer first, then correct the premise if needed. |
| WATCH | Stance narration: "where I'll hold", "on reflection", "that sharpens my conclusion" | Give the updated answer instead. Plain "to be fair" is fine. |

**Fix:** make the change and use the new wording.

**Examples**
- "We will describe it as a pilot rather than as a full study." → "We now call it a pilot study." Match the tense and scope the source states: don't claim a change was made if the source only promises it.
- "with the speed claim reframed" → "with the speed claim reworded to [what it now says]"

## 5. Narrating process and status

**The job:** reporting work. People say what changed, where, and how it was checked. They narrate intentions at most once, as a promise.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| DENY | "Now let me…" and "Let me X:" before an action | On sight in any deliverable: a final message, a report, a document. "Now let me turn to" in a speech is fine. |
| WATCH | "Let me look at…", "I'll start by…", sentence-initial "Now", "Now the tests:", "Now do the X.", "Turns out" | In final messages and documents. Ignore live tool-use chatter. Keep "let me know". |
| WATCH | Bare verdicts: "Done.", "Verified.", "Confirmed.", "Fixed.", "All green." | When the same message doesn't say what changed, where, and how it was checked. "Done." directly under a specific request is fine. |
| WATCH | Status words: "untouched", "caught", "clean", "cleanly" | When the word stands in for a named check. Two or more in one sentence always. Keep git and code-review terms of art. |
| WATCH | Verification compounds: "byte-identical", "re-derived", "re-measured", "root-caused", "mutation-checked" | Unless the command and its output, or a file and line, are given next to it. |
| NOTE | "pre-existing", "flaky", "unrelated to my change" | Keep only with evidence, e.g. "[test] also fails on main at [commit]". |
| NOTE | "Now I see the issue!", "as I suggested earlier" | State what was found. |

**Fix:** delete the narration, and report the result with its evidence.

**Examples**
- "Done." → "Renamed [X] and updated [N] references; [the check] passes."
- "Your tree is untouched and clean." → "I made no changes to your working tree; `git status` shows nothing to commit." (only if that is what was checked)
- "outputs are byte-identical" → "`cmp a.csv b.csv` reports no difference"
- A human writer does it this way: "I tested it in the newest TF build and the error still seems to be there."

## 6. Concession, correction, confession, praise

**The job:** admitting a weakness, accepting a correction, disagreeing, or responding to the user. People say "we agree that…", name the specific point, and say what changes.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| DENY | "You're absolutely right!" as the opening of a turn | On sight. Plain "you're right that X" is fine. |
| WATCH | "concede", "concedes", "conceded" | Always when a document, section or result is the subject, or when the model narrates its own concession. In a rebuttal, "we concede that [specific point]" is acceptable once. |
| WATCH | "You're right to push back", "that's on me" | Always. Keep "good catch" when the error is named right after it. |
| WATCH | Debate moves in replies: "Here's where I'd push back", "hold the line", "half right" | In replies to a user. |
| WATCH | Performed confession: "I made two errors this session. I owe you an explanation", "What I'd do differently" | Rewrite as what was wrong, its effect, and the fix. |
| WATCH | Therapist register in chat: "sit with that", "that's not nothing", "X is real, and it's worth naming" | In chat replies. Respond to the specific situation instead. |
| NOTE | Graded praise: "unusually well structured", "a good instinct", "sharp question" | Drop the grade and respond to the content. |

**Examples**
- "the Limitations section conceded exactly that" → "our Limitations section admits this but does not say how it affects [the result]"
- "You're absolutely right!" → "Yes, [what was right]; [what changes]."
- "Here's where I'd push back:" → "I disagree about [X] because [Y]."
- A human writer does it this way: "Great point, I take back what I said about RAM."

## 7. Caveats

**The job:** limiting a claim. People put the caveat next to the claim it limits, and they name the specific gap.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | A trailing coda after the answer: "One thing worth noting…", "One caveat", "Separately,", "For what it's worth" | When it follows the answer with a formula, or recurs every message. Move a real caveat inline. |
| WATCH | A caveat acknowledged, then ignored | This is a semantic check. Don't change the conclusion yourself; point out the tension in your note for the writer to resolve. |
| WATCH | A lecture instead of an estimate: "a confident guess is worse than…", "What I can tell you is" | Replace with one sentence of uncertainty plus what is known. |
| WATCH | "deliberately" with no reason in the same or the next sentence | Add the reason if the source has it; otherwise cut the word. |
| NOTE | Two-way hedges and deflating tails: "may still be defensible, but", "and no more" | State the position and its one real condition. Never delete hedges to "fix" this. |

**Examples**
- "X improves accuracy. One caveat: this is dev-set only." → "X improves accuracy on the dev set (the test set was not run)." Only write the parenthetical if the source says so.
- "I deliberately left the Windows build out" → "I left the Windows build out because [reason]", or "I left the Windows build out"
- A human writer does it this way: "As a caveat, note that these results are not perfectly comparable as …"

## 8. Contrast frames

**The job:** correcting a view. People contrast only against a view someone holds, and they use "but", "instead of", "however" or "neither…nor". Claude appends contrasts nobody asked for.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | ", not Y" tails: "Every number came from running the code here, not from a README." | Rewrite when there is more than about one per 300 words, when two paragraphs in a row end on one, or when nobody proposed Y. Keep it when it corrects a stated or likely misreading. |
| WATCH | "no X, no Y": "No fitter, no choice model." | In status reports and technical prose. Deliberate rhetoric is fine. |
| WATCH | "rather than" | Above about one per 400 words, or when Y is a straw alternative. |
| WATCH | "It's not X, it's Y", "isn't X; it's Y", "not just X, it's Y", "less like X and more like Y", "less X, more Y" | Apply the one-sentence test: delete the negated part, and if the meaning survives, rewrite as the positive claim. |
| WATCH | Stranded-auxiliary twists: "The tool died; the data didn't." | In expository prose. |

**Keep:** in Opus-family text, the same-clause "not X but Y" and "not only X but also Y" are ordinary. Claude uses them less than people do.

**Examples**
- "Every number came from running the code here, not from a README." → "Every number came from running the code here."
- "No fitter, no choice model." → "There is no fitter or choice model yet."
- "The gap isn't the API, it's where the token comes from." → "The problem is where the token comes from."
- "The tool died; the data didn't." → "The tool crashed, but the data was saved."
- A human writer does it this way: "Closing this issue as it's a question, not a bug or feature request."

## 9. Endings

**The job:** finishing a paragraph or a message. People end on the last fact, a next step, or an open question. In the sampled Opus 5 chats, 7.7% of paragraphs ended on a quotable contrast or verdict line. Human writers do this in 0.3 to 2.5% of paragraphs.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | A last sentence that restates the paragraph as an epigram or verdict, often built as "X, not Y", "That's the whole X.", "That's the real cost." | When two paragraphs in a row end this way, or more than about one in four. One closing line per document is fine. |
| WATCH | "which is exactly the rule / why / what…" linking back to the writer's own point | Rewrite as "which is why…", cite the rule, or drop the link. |
| WATCH | Preview, body, recap; an opening list of contents; a closing summary nobody asked for; "In summary"; "In short," opening a closing recap | In anything under about 800 words, cut either the preview or the recap. "In short" mid-text, introducing a real summary of a long argument, is fine. Teaching material does this legitimately. |
| WATCH | Closing offers: "Want me to…?", "Shall I…?", "Which way?" | When the next step is obvious or already agreed. A real decision question that states its options is fine. |
| NOTE | A fact welded to a maxim: "[fact], and nobody checks that." | Keep the fact; drop the maxim. |

**Examples**
- "That's the whole plan: a weekly check of the error logs." → delete it, or "We will check the error logs weekly."
- "Want me to implement that?" → delete it, or "I'll [next step] next unless you prefer [alternative]." (only if both options are in the source)
- A human writer does it this way: "We clarify this in the new version of this paper."

## 10. Counting

**The job:** listing. People name the category ("several concerns") or just list the items.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | "Two things:", "Three things I'd like from you:", "all three" | When the list follows at once, or when "all three" refers to items not just named. |
| NOTE | Three items by default; evenly balanced "on one hand / on the other" | List as many items as there are. |

**Examples**
- "Two things I'd like from you:" → "Could you send [A] and [B]?"
- A human writer does it this way: "However, I have several concerns about this paper as follows."

## 11. Marked words and metaphor

**The job:** naming ordinary things. For each of these, a plainer default word exists that means the same thing. People use the default: "manually" never appeared in the Claude sample (about 88,000 words), against roughly 4 times per 100,000 words of human text, and "ends up" was the same.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | "by hand" for manual checking or editing | Use "manually". Keep for physical or handwritten work. |
| NOTE | "verbatim" | Prefer "quoted" or "in full" when either works. |
| WATCH | Values or ideas that "sit", "land" or "live" somewhere | Use "is about" or "ends up in". Keep for merged changes ("landed in commit abc"). Two or more in one paragraph, always. |
| WATCH | "the shape of X" meaning its structure | Clusters only. Never flag tensor or array shapes. |
| NOTE | "substrate", "ledger", "surface" (as a verb), "register", "grain" as general abstractions | Only inside a cluster: "shows the error", "a list of decisions". |
| WATCH | "defensible", "airtight", "holds up" as one-word verdicts | Use "reasonable" or "correct" plus the reason. Keep once in a methods defense where it is the precise word. |
| WATCH | Courtroom words for software or stance: "refuses", "ruling", "verdict", "premise", "holds", "stands" | Code "rejects" and "returns". Keep for mathematical claims ("the bound holds") and real legal text. |
| WATCH | Detective words in debugging: "smoking gun", "the culprit", "the tell" | Use "the cause". |
| NOTE | "belt-and-suspenders" | Only when repeated. |
| WATCH | Dev-ops verbs outside engineering: "wire", "land", "ship", "gate", "harden", "bake" | Only in prose for non-developers: papers, emails, reports. |
| NOTE | Exhaustive negation used as evidence: "nothing in it does X", "nobody has counted it" | Say what was checked. |
| WATCH | Abstractions acting with vivid verbs: "the disk will not lie to you", "doesn't survive contact with the data", "vouches", "argues back" | Rewrite the vivid verbs, and any paragraph with two or more personified subjects. Keep "the paper argues", "the data show", "the compiler reports". |
| WATCH | Noun stacks and coined hyphen compounds | In explanations addressed to a person. Specs and changelogs can stay compressed. |
| WATCH | A label or metaphor coined once and reused across paragraphs | Replace it with the literal description, or define it once. A defined technical term may recur. |
| WATCH | Mannered prose: a metaphor or flourish where a literal phrase says the same thing ("a dial worth turning", X "wearing Y's clothing", "dressed as") | Use the literal phrase ("a parameter worth varying"). In personal essays, keep a figure the writer chose when no literal phrase carries the same meaning. |
| NOTE | Older Claude vocabulary: "comprehensive", "robust", "nuanced", "production-ready" | Useful for dating text only. Replace self-praise with a check result. |

**Never swap a word for a sibling from the same family.** "load-bearing" → "the crux" and "honest" → "straight" are displacement, not fixes.

**Examples**
- "sits near 40%" → "is about 40%"
- "the guard refuses empty input" → "the guard rejects empty input"
- "Found the smoking gun: the cache key omits the locale." → "The cause: the cache key omits the locale." Better still: "The cache key omits the locale."
- "doesn't survive contact with the source data" → "is contradicted by the source data"

## 12. Sentence shapes

**The job:** building sentences. The fix is to rebuild the sentence from its main point, not to swap words inside the same skeleton.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | Fragment runs and one-line drama paragraphs: "Stopped. All of it." | Rewrite runs of two or more fragments, and any fragment that asserts something without evidence. |
| WATCH | Mirrored clauses joined by a semicolon or colon: "A does X; B does Y." | When mirrored frames repeat, two or more in a paragraph. Never flag a single semicolon. |
| WATCH | Chiasmus and balanced antithesis used for effect | Rewrite as a plain claim. |

Stranded-auxiliary twists and clefts are covered in sections 8 and 1.

**Keep:** a single short sentence, and deliberate anaphora.

**Examples**
- "Stopped. All of it." → "I stopped all [N] workers." (with the count from the source)
- "A does X; B does Y." → "A does X, but B does Y, because [reason]." (or "while", if there is no reason)

## 13. Punctuation and formatting

**The job:** pacing and emphasis. People use commas, parentheses, "which" and new sentences where Claude uses dashes and colons. The sampled Opus 5 chats ran about 17 em dashes per 1,000 words; the human corpora ran 0.1 to 3.5.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | Em dashes | When there are more than about 3 per 1,000 words; when a dash delivers a reveal, tacks on an afterthought, or switches subject mid-sentence; or when a dash shares a sentence with a ", not Y" tail or a closer. A single paired dash around an aside, and dashes in ranges and notation, are fine. |
| NOTE | Pivots done with colons, semicolons and dashes where "however", "but" or "because" belong | Add the connective. Never delete "however". |
| WATCH | Bold labels ("**Cause:** …") and bold spans inside running prose | In prose meant to be read straight through: emails, papers, short answers. Keep them in reference documents and checklists. |
| WATCH | Headers, tables and before/after comparisons in replies nobody asked to be structured | In replies under about 300 words. Answer in a few sentences instead. |
| WATCH | "→" used as a verb in sentences | Use "becomes", "leads to" or "then". Keep it in code, tables and diagrams. |
| NOTE | ✅ lists and a 🚀 closing line | Replace with a sentence saying what passed. |
| NOTE | Title Case headers and "---" dividers | Leave them. This is house style. |

**Fix for dashes:** rebuild the sentence with a comma, parentheses, "which", a conjunction or a full stop. A colon or semicolon dropped into the dash's place is displacement. Curly vs straight quotes are house style, so leave them.

**Examples**
- "The clamp is load-bearing — overflow cases, all with no note" → "The clamp handles the overflow cases, and none of them is documented."
- "**Cause:** the cache key omits the locale." → "The cache key omits the locale."
- "A → B" → "A becomes B"
- A human writer does it this way: "If we assume 4 people per startup, which is probably an overestimate, that's 2500 new companies."

## 14. Documents and code comments

**The job:** describing a system or a text. People describe its current state.

**Forms and when to act**

| Tier | Form | When to act |
|---|---|---|
| WATCH | Documents written as a changelog against an earlier version: "Revised:", "Retracted:", "What changed in v3" | Describe the current state. Changelogs and rebuttal change-lists are exempt. |
| WATCH | Comments that talk to the reviewer, explaining why the change is correct or what the next line does | Keep only constraints the code can't show. Match the codebase's comment density. |
| WATCH | "now uses X instead of Y", "previously" in comments and docs | Describe current behavior. Commit messages and changelogs are exempt. |
| NOTE | Attribution trailers ("Generated with Claude Code", "Co-Authored-By") | Leave them. Removing them is the author's decision. |

**Examples**
- "Revised: the effect is smaller than first reported" → "The effect is [size, from the source]."
- "now uses a set instead of a list" → "uses a set for O(1) membership checks" (only if the source gives the reason)
