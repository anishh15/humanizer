# Genre and source-model adjustments

Read this in step 1 of the workflow, once you know what kind of text you have. Each genre section says which pattern families matter most, what must stay, and anything that departs from the defaults in SKILL.md. The hard constraints in SKILL.md apply in every genre.

## Contents

- Chat replies and agent status reports
- Research writing (papers, reviews, rebuttals)
- Technical docs, READMEs, code comments
- Email and messages
- Essays, blog posts, personal writing
- Journalism-style exposition
- Encyclopedic text
- Marketing copy
- Legal, PR and political text
- Fiction
- Source-model profiles

## Chat replies and agent status reports

**Focus:**
- Self-narration ("Let me…", "Now…").
- Status words that give no evidence ("Done.", "untouched", "caught").
- Recap-plus-offer endings.
- Trailing caveats.
- Headers or tables in short replies.

**How it should read:**
- Put the answer or outcome first.
- Say what changed, where, and how it was checked.
- Give one caveat, inline, only if it's real.
- Ask a real question when a decision is needed, and state the options.

**Keep:** "I think", questions to the user, and a plain "Yes" or "No" as the opening word.

## Research writing (papers, reviews, rebuttals)

**Focus:**
- Role labels ("headline result", "the key insight").
- Importance metaphors ("load-bearing", "carries the paper").
- The concede family, especially with a document as the subject.
- Narrating a framing choice ("we will describe it as X rather than Y").
- Courtroom words ("defensible", "the premise holds").
- Trailing caveats.

**The human forms:**
- "we show that" to announce a result.
- "we agree that" or "we acknowledge" to accept a point.
- A limitation named with what it changes.
- Past tense for revisions that were actually made.

**Keep:**
- Plural "we", and precise reporting verbs ("shows", "demonstrates").
- Hedges on uncertain claims.
- Attributive hyphens ("high-quality", "cold-cache").
- Dashes in numeric ranges ("2001–2022").
- Standard terms ("holds" for a theorem, "by construction" when a construction is given).
- One "it is worth noting that" in a long paper.

## Technical docs, READMEs, code comments

**Focus:**
- Comments that talk to the reviewer or narrate the change.
- "now uses X instead of Y" wording in docs.
- Documents written as a changelog.
- Unrequested explanation.
- Coined labels.

**Keep:**
- Lists, numbered steps, tables of real data, headers and code blocks.
- Terms of art ("seam", "applies cleanly", "silently" for documented behavior).
- Uniform sentence structure in reference sections, which is correct there.
- Literal machine subjects ("the compiler reports").
- Dev-ops verbs like "ship" and "wire", which are fine in engineering prose.

**Leave alone:** comments that record a constraint the code can't show. Match the codebase's comment density.

## Email and messages

**Focus:**
- Essay polish in a message.
- Em dashes, emoji bullets, arrows.
- Announcements ("Quick update:" is fine; "Two things:" before two items is not).
- Candor labels.
- Closing offers that aren't real.

**How it should read:** the first sentence carries the point.

**Keep:** the writer's own greeting, sign-off and level of formality.

## Essays, blog posts, personal writing

**Focus:**
- Mannered flourishes.
- Performed candor.
- Fragment runs.
- Quotable paragraph closers.
- Staged contrasts ("It wasn't X. It was Y.").

**Keep:**
- The stance, feelings, humor and asides the writer already has.
- A figure of speech the writer chose when no literal phrase carries the same meaning.

**Never add:** anecdotes, sensory detail, opinions or confessions. Ask for a writing sample when the piece is in the writer's own voice.

## Journalism-style exposition

**Focus:**
- Scene-setting leads.
- The setting → event → expert → significance template.
- Quotes parked at the end of each paragraph.
- Theatrical gestures attached to quotes.
- Recap-plus-optimism endings.

**How it should read:**
- Open on the news or the fact.
- Work quotes into paragraphs, with commentary around them.

**Keep:**
- Quotes byte-exact, with speech tags outside the marks.
- Wire conventions ("Dr. X of Y University").
- Sparse imagery.
- Uneven sourcing ("declined to comment").

Don't impose "show, don't tell" on news.

## Encyclopedic text

**Focus:**
- Editorializing ("stands as a testament to", "plays a pivotal role").
- Process narration ("A review of the published sources shows").
- "Challenges" and "Future outlook" sections.
- Credentialing formulas ("has been featured in", "is regarded as one of").
- Attribution larger than the sources support ("highlighted by several publications" for a passing mention).
- Summary-shaped headings.

**How it should read:**
- Neutral tone, no first person.
- Plain "is" and "has".
- Short navigational headings ("Reception").
- The platform's markup (wikitext, not Markdown).

**Never "correct" a claim you can't verify.** Keep it as written and flag it for the user.

## Marketing copy

**Focus:**
- Vague adjectives ("seamless", "powerful", "engaging").
- Sales language.
- Triads of qualities.
- Significance inflation.

**How to fix:** replace an adjective with the concrete claim the source makes. If there isn't one, cut the adjective.

**Keep:**
- Skimmable structure.
- One deliberate tagline.
- A list of three when there really are three items.

## Legal, PR and political text

**Keep:**
- Antithesis, tricolon and anaphora. They are native to these genres and predate language models.
- Defined terms, verbatim.

**When to act:** only on clear clusters of Claude-specific staging (role labels, candor labels, narration).

## Fiction

**Fix at sentence and paragraph level:**
- Stock reaction tags and sensory phrases: "flickered", "a gaze that", "her voice barely a whisper", "eyes never leaving", "the air thick with the scent of", "a smile playing on her lips", "took a deep breath", "hung in the air", "the weight of", "unspoken", "for a long moment", "paused", "stared", "said quietly".
- Templates like "a mix of pride and relief".
- A feeling explained right after the scene has shown it ("and I felt a sudden, sharp pang of grief").
- Moral wrap-ups and closing thematic commentary.
- Stock names (Elara, Kael, Sarah Chen, Aldric, Elena Voss).
- The quiet/hum/echo/liminal/whisper atmosphere cluster.
- Purple or synesthetic metaphor ("sorrow tasted of metal").
- Dialogue that turns into philosophical debate.

**Delete by preference.** Expert editors mostly delete or replace. They rarely insert.

**Flag, but never rewrite** (these are plot, and changing them changes the story):
- tidy cause-and-effect;
- protagonists who resolve everything through their own choice or insight;
- flat escalation;
- no subplots;
- strictly linear time;
- moral clarity where ambivalence would be truer;
- a setting that mirrors the mood.

**Invention:** new sensory detail or texture is allowed only when the user asks for creative revision. Plot facts, names and events stay fixed. Humans name emotions outright more often than models do, so an explicit "she was angry" is not a flaw.

## Source-model profiles

These profiles describe Claude models from 2025–2026. Habits change a lot between releases, and other models now copy some of Claude's, so treat them as hints. Use them only when the user says which model wrote the text. Otherwise go by the genre and the patterns you see.

| Source | What it over-produces | Emphasis |
|---|---|---|
| Opus 5, Opus 4.7, Opus 4.8 | Role labels and marked words ("headline", "load-bearing", "genuinely", "concede", "by hand"); ", not Y" tails; paragraph closers; about 17 em dashes per 1,000 words; long answers mixing long multi-clause sentences with fragments; headers and tables nobody asked for | The full catalog. Expect the text to get shorter. |
| Opus 5.5 | Far fewer em dashes, "genuinely" and "the honest answer" than Opus 5. Instead: "In short," closing recaps, extra bullets and summary lines, helper phrasing ("can help you", "makes it easier", "is especially helpful"), "less X, more Y" contrasts, and the main point buried under a long reply | Endings and recaps, structure nobody asked for, putting the point first. Don't use dash density as a sign here. |
| Fable 5, Fable 5.1 | Mannered prose; dense paragraphs with few breaks; sparse formatting; source passages reproduced without quotation marks; fewer of the stock phrases | Replace figures with literal phrases. Add paragraph breaks and split long sentences. Keep and add needed structure. Check for unmarked borrowing and quote or reword it. |
| Sonnet 4.x, Sonnet 5 | "It's not X, it's Y" reversals (3.9–4.9× the human rate in Sonnet 4 and 4.5); fragments; em dashes in Sonnet 5 | Weight contrast frames more. |
| Opus 4.5 | Em dashes (16.8× human); "conversely", "nevertheless"; "This document…" openers; about half the human rate of passive voice | Dashes and transitions. Keep passives. |
| Haiku 4.5 | Very high contraction rate; safety disclaimers on sensitive topics | Don't add contractions. Cut disclaimers nobody asked for. |
| Other or older models | Generic AI patterns | Also read `generic-patterns.md`. |
