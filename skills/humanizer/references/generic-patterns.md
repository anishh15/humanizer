# Generic AI patterns (other models and older Claude text)

Read this only when the text comes from a non-Claude model, from a Claude model older than 4.5, or from an unknown source that shows the patterns below. Current Claude models rarely produce them, so they are not evidence of Claude authorship. Act only on clusters: three or more of these in a passage, or one of them repeated. A single "crucial" or one list of three means nothing.

## Chat and tool residue

Act on sight. These are artifacts, not style.

- Assistant wrappers: "Certainly! Here's…", "I hope this helps!", "Let me know if you'd like…", "As an AI language model…"
- Knowledge-cutoff disclaimers and speculation about missing information ("While specific details are limited…").
- Citation and tool artifacts: `oaicite`, `turn0search0`, `utm_source=chatgpt.com`, `[cite: 1]`, `【】` and `†` markers, `↩`, and placeholder text ("[Insert name]").
- Markdown inside a non-Markdown target (bold and `##` in wikitext, for example).

## Inflation and vague attribution

Fix by stating the concrete fact the source gives, or cut.

- Significance inflation: "a testament to", "plays a pivotal role in", "marks a significant milestone", "in today's evolving landscape", "stands as a beacon".
- Promotional tone: "nestled in", "vibrant", "rich tapestry", "breathtaking", "seamless".
- Vague attribution: "experts say", "observers note", "is widely regarded". Name the source only if the text already names it; otherwise narrow the claim.
- Participial commentary tails: ", highlighting the importance of…", ", underscoring…", ", reflecting…".
- Copula avoidance: "serves as", "stands as", "boasts", "features" where "is" or "has" works.

## Stock vocabulary (a cluster signal only)

These words were over-used by 2023–2025 models: delve, tapestry (abstract), testament, underscore (verb), intricate, interplay, meticulous, pivotal, realm, showcase, foster, garner, bolster, enduring, vibrant, landscape (abstract), "deep dive", "align with", commendable, noteworthy, "it is important to note", "in the realm of". Several are also ordinary words that count only in a dense group: additionally, crucial, enhance, highlight (verb), key (adjective), valuable, robust (figurative), emphasizing. The list changes with every model generation, so treat it as perishable.

Each of these words is ordinary English and is standard in some registers and dialects. "Delve" is common in Nigerian English, for example. So never flag a single one, and never replace one with a rarer synonym.

## Structural templates

- "Despite its [strengths], [X] faces challenges…" followed by a hopeful "future outlook" ending.
- "Not only X but also Y" repeated through a passage.
- A reflexive list of three qualities.
- "From X to Y" sweeps that hide the actual distinctions.
- "a [noun] of [abstract noun] and [abstract noun]" ("a mix of pride and relief").
- Every paragraph closing on a one-line summary.

## What does not count

These are not signs of AI writing:
- perfect grammar;
- formal or academic tone;
- passive voice;
- long words;
- no contractions;
- a single em dash or semicolon;
- isolated transitions ("Additionally");
- unsourced statements;
- British or American spelling;
- curly quotes.

Human writers, especially non-native and technical ones, produce all of these.
