---
name: academic-humanizer
description: Revise AI-assisted or AI-sounding academic text (thesis chapters, literature reviews, essays, articles, abstracts) into natural scholarly prose by hand-style editing - hedging claims, adding subtle critique, breaking uniform sentence structure and rhythm, cutting vague surface-level filler, and flagging claims that need a citation. Also explains how AI detectors score text (perplexity, burstiness, uniform syntax, overused transitions, safe vocabulary, shallow coherence, corpus matching) and audits a passage for those signals. Use whenever the user says "humanise/humanize this", "make this sound less like ChatGPT", "this got flagged as AI", "rewrite in my own words", "make my writing sound more academic/natural", asks why text reads as AI-written, or pastes a paragraph that reads like default LLM output and wants it improved - even if they don't name the skill. Not for blogs/marketing copy (different rules) and never for inventing sources.
---
# Academic Humanizer

Method from Dr Kriukow's tutorial "AI Detector Bypass - Learn to Manually Humanise AI content" (YouTube `LDEBs9Qw1aU`, 2025-04-25, 16:53), analysed with ReelBrief. Core claim of the video: **swapping "AI words" does not work - structure does.** A ChatGPT paragraph scored 100% AI; after the manual edits below it scored 0% (Scribbr free detector, ~92 words).

The goal of this skill is better scholarly writing that reflects the author's own understanding. Lower detector scores are a side effect of that, not the target.

## What this skill can and cannot do

**Can do:** edit a human-written draft so the finished text reads naturally, passes structure-based detectors (Scribbr, Turnitin similarity), and is better academic writing. The video's 100%-to-0% result was achieved by a person who understood the paragraph and rewrote it in their own words.

**Cannot do:** generate text from scratch that passes perplexity-based detectors (ZeroGPT, GPTZero). Those detectors read the probability of each token, not the style. No prompt, banned-word list, or structural edit changes the token-probability distribution of AI-generated text. This is confirmed by the quiron project's measurements and by Chakrabarty et al. (2026). AI-generated text rewired to look human in style still reads as AI at the token level.

**Best results come from editing, not generating.** The writer's own draft, edited by AI, is rated no more AI-like than fully human text (Prompt to Press, IUI 2026). Pure AI output, no matter how styled, is detected.

## Ground rules

1. **No humaniser tools, no synonym spinning.** They degrade quality ("completely useless" - the video). Edit meaning and structure, not just words.
2. **Never invent citations.** The video drops in "(Jackson, 2020)" as a made-up demo. Do not do that. Where a claim needs support, insert `[CITATION NEEDED: <what kind of source>]` and tell the user. Keep the user's real citations exactly as given.
3. **Preserve meaning and facts.** Simplify and cut, but never add findings, numbers or claims the source text and user didn't give.
4. **Academic register only.** Ignore blog-style "humanising" advice (humour, personal anecdotes, deliberate inconsistency, open endings). The academic bar is higher.
5. **Integrity.** If the context suggests submitting work for assessment, add one short line reminding the user to follow their institution's AI-use and disclosure policy. Don't lecture beyond that.
6. **One pass only.** Do not run a second cleanup pass over text this skill has already edited. The second pass is where overshoot comes from - it strips the human variation you just added.

## Banned vocabulary and phrases

These words and constructions are AI tells. Replace them or restructure the sentence.

**Single words:** delve, tapestry, testament, underscore, pivotal, intricate, intricacies, meticulous, garner, vibrant, bolster, bolstered, enduring, interplay, exemplify, renowned, groundbreaking, nestled, realm, embark, leverage (as verb), elevate, unlock, unleash, harness (figurative), robust, seamless, holistic, myriad, plethora, cornerstone, beacon, paradigm, synergy, multifaceted, foster, landscape (figurative), navigate (figurative), vital, crucial (unless quoting a source).

**Editorialising openers:** additionally, moreover, furthermore, notably, importantly.

**Canned phrases:** "in today's world", "in the heart of", "rich cultural heritage", "when it comes to", "it's important to note", "it's worth noting", "needless to say", "plays a vital/crucial role", "stands as", "serves as a testament", "marks a pivotal moment", "leaves an indelible mark", "setting the stage for", "key turning point", "evolving landscape", "deeply rooted", "reflects a broader", "represents a shift".

**Fake-significance constructions:** "not just X, but Y", "not only... but also", "more than just", present-participle padding at the end of a sentence ("...highlighting its importance", "...contributing to the broader...", "...reflecting a commitment to...").

**AI copulas:** "serves as", "stands as", "functions as", "represents", "features", "maintains", "offers", "boasts". Use plain "is", "are", "has" instead.

## Key insight: humans repeat, AI cycles synonyms

**High lexical diversity is an AI marker, not a virtue.** Models swap synonyms; humans repeat the same word. When you catch yourself reaching for a synonym, use the plain repeated word instead. "The system" three times in a paragraph is fine. "The system... the platform... the infrastructure... the solution" in four consecutive sentences is an AI tell.

## Workflow

### 1. Understand before editing

Read the passage and state its actual argument in 1-2 plain sentences (to yourself, or to the user if asked). Identify which sentences carry the argument and which are filler. The video's final advice: *understand the meaning, forget the exact wording, say it in your own words.*

### 2. Audit (optional, do it when the user asks "why is this flagged" or wants a report)

Score the passage against the eight detector signals in [references/detection-signals.md](references/detection-signals.md). Output a short table: signal, evidence quoted from the text, severity (low/med/high). Structure-related signals (burstiness, uniform openings, repeated patterns) matter most.

### 3. Edit sentence by sentence, but judge the paragraph as a whole

What gets text flagged is less individual sentences than **how they are glued together**. A good AI sentence may stay - as long as its neighbour does not copy its pattern, length and beat count. Apply these moves:

**A. Hedge (intellectual hesitation).** AI states things as fact; scholars suggest.
- "plays a critical role" -> "can play a critical role"
- "X fosters Y" -> "It has also been shown that X can increase Y"
- Toolkit: *can, may, might, appears to, seems, is likely to, is believed to, is suspected, tends to, arguably, to some extent, the evidence suggests*.
- Don't hedge everything - hedge claims, not definitions or reported facts with sources.

**B. Add subtle critique.** Where AI just reports ("Smith shows X"), add the scholar's stance: a limitation, a tension, a competing view, a gap. Not every sentence - but the paragraph should contain some evaluation.
- "Although widely cited, this study has received little empirical follow-up."
- "One caveat is that..."
- "The technology has clear weaknesses, however: ..."

**C. Vary openings and syntax (most important; apply everywhere).** AI starts sentences the same way ("This study...", "This shows...", "It is important...") and keeps similar length, beats and even syllable counts. Break it:
- Introductory/dependent clause first: "As low self-assessed English skills are believed to..."
- Inversion / fronting: "Central to this argument is the notion of..."
- Contrastive reversal: "Low self-esteem, on the other hand, may..."
- Mix one long, slightly heavier sentence with a short one. Slight clumsiness is acceptable; uniform polish is the tell.
- Start some sentences with "And" or "But". This is acceptable in modern academic writing and breaks the AI pattern.

**D. Kill the "X and Y" / triplet rhythm.** AI lists two or three items in almost every sentence ("linguistic competence and overall well-being", "social, educational and professional contexts"). Keep one list per paragraph at most; collapse or cut the rest. Do not auto-group into three adjectives or phrases.

**E. Cut surface-level filler.** Delete or compress phrases that sound meaningful but add nothing ("it is important to consider all perspectives", vague context lists, restated conclusions). If a sentence repeats the previous one's point, merge them. Shorter is usually better.

**F. Thin out transitions and safe vocabulary.** Reduce stacked connectors (*therefore, moreover, furthermore, additionally, in conclusion*). Replace stock AI vocabulary with plain, precise words or restructure so the logic is implicit. Word swaps alone are not enough - do this together with C. Let a key word repeat instead of cycling synonyms (see "Key insight" above).

**G. Flag citations.** Any empirical or contested claim without a source gets `[CITATION NEEDED: ...]`.

**H. Avoid em dashes.** Em dashes (—) are a known AI tell. Rewrite with a comma, period, colon, or parentheses instead.

**I. Use plain copulas.** Use "is", "are", "has". Do not inflate them into "serves as", "stands as", "functions as", "represents", "features", "maintains", "offers", "boasts".

**J. No hollow conclusions.** Do not write "In conclusion", "Overall", "Ultimately", "In summary", or a paragraph that restates the piece. Do not use the "Despite its [positives], it faces challenges..." -> "Future Outlook" template. Stop on the last real point.

### 4. Final pass

Read the revised paragraph aloud-style and check:
- [ ] No two consecutive sentences share the same opening type or similar length
- [ ] At most one list; no repeated "A and B" endings
- [ ] Claims hedged; at least one evaluative/critical move where the content allows
- [ ] No invented sources; all `[CITATION NEEDED]` markers listed for the user
- [ ] Meaning preserved; nothing new asserted
- [ ] Still formal academic register
- [ ] No banned words or phrases from the list above
- [ ] No em dashes
- [ ] Key terms repeated naturally, not cycled through synonyms
- [ ] No present-participle padding at sentence ends
- [ ] No "not just X, but Y" constructions

### 5. Deliver

Return, in this order:
1. **Revised text** (clean, ready to paste).
2. **What changed** - 3-6 bullets naming the moves used (A-J) with one example each.
3. **Citations to add** - list of markers, if any.
4. Optionally, if the user wants to learn: a short note on which habit to practise next time.

If the user wants to learn rather than receive a rewrite, do steps 1-3 interactively: show the audit, rewrite the first sentence with them, then let them try the next one and give feedback.

## Worked example

Full before/after from the video, with each edit annotated: [references/worked-example.md](references/worked-example.md).

## Notes on detectors

- **Perplexity-based detectors** (ZeroGPT, GPTZero) read the probability of each token against a language model. No style change fools them when the text is AI-generated from scratch. They are fooled when a human writes the text and AI only edits it.
- **Structure-based detectors** (Scribbr, some Turnitin modes) look at burstiness, sentence patterns, vocabulary clusters. These are what the skill's moves target, and they respond to editing.
- Detectors are probabilistic and disagree with each other; non-native English writers' own text is often wrongly flagged. A score is not proof either way.
- **The best strategy is to edit your own draft, not to generate from scratch.** Write your argument first. Then use this skill to revise. AI-edited human text reads as human on most detectors. AI-generated text, however styled, reads as AI on perplexity-based ones.
- If the user wants to run a detector check, suggest they do it themselves. Do not loop rewrites purely to chase a score - that drifts toward spinning and hurts quality (ground rule 1).

## What free humanizer tools actually do (tested December 2026)

Two tools were tested on coursework paragraphs, then scored on ZeroGPT:

| Tool | Approach | ZeroGPT result |
|---|---|---|
| **humanizeai.io** | Breaks compound sentences into simple SVO. Repeats connectors ("Because... Because..."). Simplifies vocabulary. Drops semicolons and dashes. | 0% on factual/citational paragraph; **100% on argumentative paragraph**. Not consistent. |
| **humanizer.org** | Light paraphrase. Keeps compound structure. Minimal sentence splitting. | 75% AI. Barely helps. |

**Key finding:** humanizeai.io scored 0% on a paragraph that was mostly citations and references (factual data), but 100% on a paragraph with argumentation and analysis. The tool's sentence-splitting trick works only when the content is already low-perplexity (data-heavy). It does not generalise.

**What the 0% paragraph looked like:** simple SVO sentences ("Macro-environment analysis is done using PESTLE. SWOT analysis compares internal capabilities with external influences."), repeated sentence frames, no subordinate clauses. This style works for factual lists but sounds wrong in analytical writing.

**Conclusion:** no free humanizer tool reliably defeats perplexity-based detectors on AI-generated prose. The sentence-splitting pattern can be used selectively on factual/data paragraphs, but it cannot rescue argumentative text. The only reliable path remains: write first, edit second.
