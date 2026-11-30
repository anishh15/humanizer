# Worked examples

Read the one closest to your text when you're unsure how far to go. They are varied on purpose, so don't copy one shape of rewrite. In every "after", each fact comes from the "before", and nothing is invented.

## Contents

1. Agent status report (rewrite)
2. Rebuttal paragraph (rewrite)
3. README paragraph (rewrite)
4. Email (light touch)
5. Personal essay (rewrite, no sample)
6. Product claim (with a question for the writer)
7. Fiction paragraph (rewrite at sentence level)
8. Human-written text (no changes)
9. Human email with a dash and a list of three (no changes)

## 1. Agent status report (rewrite)

Before:

```text
Done. The trap was in `conftest.py` — the `db` fixture was scoped to the session, not the test, so state leaked quietly between runs. I switched it to function scope and re-ran the suite: all 214 tests pass, and the integration tests are untouched.

One thing worth flagging: the suite is now ~40% slower. That's the real cost of isolation. Want me to look at pytest-xdist to win some of that back?
```

After:

```text
The `db` fixture in `conftest.py` was scoped to the whole session instead of to each test, so state from one test leaked into the next. I changed it to function scope and re-ran the suite. All 214 tests pass, and the integration tests were not changed.

The suite now takes about 40% longer. I can look at pytest-xdist to win some of that back if you want.
```

What changed:
- The result now leads. "The trap was in" became a plain statement of the cause.
- The dash reveal, the ", not the test" tail and "quietly" became one ordinary sentence with "instead of".
- "untouched" became what it means.
- "One thing worth flagging:" went. Its caveat stayed, as a sentence.
- The closer "That's the real cost of isolation." was deleted.
- The offer stayed, because it's a real choice for the user. It's now phrased as an offer, not a question tacked onto a closer.
- Every number, file name and tool name survived.

## 2. Rebuttal paragraph (rewrite)

Before:

```text
We concede the reviewer's point on training-set overlap — it is genuinely a confound, not a nuisance variable. The headline result survives: the retrieval model still leads on all four benchmarks. We will describe this as a lower bound rather than a final estimate. That distinction matters.
```

After:

```text
We agree that training-set overlap is a confound. The retrieval model still leads on all four benchmarks. In the revision we will call this a lower bound instead of a final estimate.
```

What changed:
- "We concede" became "We agree", which is what people write in rebuttals.
- "genuinely" went.
- The ", not a nuisance variable" tail went because no one in the exchange had called it that. If the reviewer had, it would stay: "is a confound rather than the nuisance variable the review describes".
- "The headline result survives:" became the result itself. "still" and "leads" were kept, because they carry the claim.
- The framing sentence keeps its future tense, because the source promises the change and doesn't report it as done.
- "That distinction matters." was deleted.
- "all four benchmarks" kept its exclusivity.

## 3. README paragraph (rewrite)

Before:

```text
The retry layer is the load-bearing piece here — it's what lets the client survive flaky networks. Every request goes through it; every failure lands in the backoff queue. No silent drops, no infinite loops. The shape of the fix is simple: exponential backoff, capped at five attempts.
```

After:

```text
Every request goes through the retry layer, which keeps the client working on flaky networks. Failed requests go to the backoff queue and are retried with exponential backoff, up to five attempts. No request is dropped silently or retried forever.
```

What changed:
- "load-bearing" became the thing the layer does.
- The dash reveal and the cleft ("it's what lets") became a "which" clause.
- The mirrored semicolon pair and the "no X, no Y" fragment became sentences.
- The colon reveal ("The shape of the fix is simple:") went, and its content joined the sentence about retries.
- "silently" and "flaky networks" stayed, because here they are ordinary engineering terms.

## 4. Email (light touch)

Before:

```text
Hi Priya — quick update. The honest answer is that we won't hit Friday. Two things are driving this: the vendor changed their auth flow, and staging has been down since Tuesday. Neither is catastrophic. Both are fixable. I'd rather flag it now than surprise you Thursday night.

Best,
Sam
```

After:

```text
Hi Priya, quick update. We won't hit Friday. The vendor changed their auth flow, and staging has been down since Tuesday. Neither is catastrophic, and both are fixable. I'd rather flag it now than surprise you Thursday night.

Best,
Sam
```

What changed:
- The candor label went.
- The count announcement went.
- The two-fragment run was joined with "and".

What stayed:
- The writer's greeting, sign-off and last sentence. They already read as a person.
- "catastrophic", because a softer word would change the claim.

## 5. Personal essay (rewrite, no writing sample)

Before:

```text
Moving to Lisbon wasn't a decision so much as a slow surrender. The city doesn't announce itself — it seeps in. The light, the hills, the rattle of the trams: each one quietly rewrote what I thought a day could hold. And somewhere in that first winter, I stopped counting the days until I'd leave.
```

After:

```text
I never really decided to move to Lisbon. I gave in to it slowly. The city seeps in without announcing itself. The light, the hills and the rattle of the trams changed what I thought a day could hold, and somewhere in that first winter I stopped counting the days until I'd leave.
```

What changed:
- The staged contrast opener became two plain statements.
- "doesn't announce itself — it seeps in" kept its image, which is the writer's, but lost the dash reveal.
- The colon reveal around the list went. The three things are real, so all three stay.
- "quietly rewrote" became "changed".

What stayed:
- The writer's own figure ("what I thought a day could hold").
- The concrete last line. It is a fact about the writer, not an epigram.

## 6. Product claim (with a question for the writer)

Before:

```text
Our pipeline is genuinely fast — the headline number is a 3x speedup, and it holds across every workload we tried. It's not a benchmark trick; it's the architecture.
```

After:

```text
Our pipeline is fast. Its main result is a 3x speedup, and it holds across every workload we tried. The speedup comes from the architecture rather than a benchmark trick.
```

Note to the writer: 3x faster than what? The draft doesn't name the baseline. Also, does "holds across every workload" mean each workload gets 3x, or that the overall figure stays near 3x? I kept your wording because the two readings make different claims.

What changed:
- "the headline number" became "its main result", which says the same thing without the label (it's one of the seven patterns rewritten on sight).
- "holds across every workload we tried" stayed word for word. Rewording it as "3x on every workload" would have made a stronger claim.
- "genuinely fast" went; the 3x figure makes the point.
- The contrast stayed, in plain form. Readers of speed claims do suspect benchmark tricks, so it answers a real doubt.
- The missing baseline was not invented. It is raised as a question instead.

## 7. Fiction paragraph (rewrite at sentence level)

Before:

```text
Mara's hands trembled as she set the letter down, her breath catching in her throat. The weight of everything unspoken hung in the air between them. She felt a sharp pang of grief — not for her father, but for the version of him she'd never get to know. In the end, some doors stay closed.
```

After:

```text
Mara's hands trembled as she set the letter down. She felt a sharp pang of grief, though not for her father. It was for the version of him she'd never get to know.
```

What changed:
- Two stock phrases ("her breath catching in her throat", "the weight of everything unspoken hung in the air") were deleted. Nothing new replaced them.
- The tacked-on moral ("In the end, some doors stay closed.") was cut, which is a sentence-level fix.
- The contrast stays because it carries the scene's point. Only the dash went.

Note to the writer: I cut the closing moral line; put it back if you want it. Whether the scene should resolve this neatly at all is a story question, so I left that to you.

## 8. Human-written text (no changes)
9. Human email with a dash and a list of three (no changes)

Source:

```text
I think the benchmark is probably fine, but I'm not sure the second table is comparable to the first. They used different tokenizers, which might explain some of the gap. We should rerun it before we cite it; otherwise a reviewer will ask, and they'd be right to.
```

Output:

```text
No changes needed. The hedges ("I think", "probably", "might"), the "but", the semicolon and the "which" clause are all ordinary human writing, and none of the Claude patterns appear.
```

## 9. Human email with a dash and a list of three (no changes)

Source:

```text
Hi all — the offsite moves to Thursday because the venue double-booked us. Bring a laptop, your Q3 numbers and something warm; the room gets cold. If Thursday doesn't work, tell me by Monday.
```

Output:

```text
No changes needed. The dash, the semicolon and the list of three are ordinary here, each item is real, and none of the Claude patterns appear.
```
