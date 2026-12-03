---
name: academic-humanizer
description: Revise AI-assisted or AI-sounding academic text (thesis chapters, literature reviews, essays, articles, abstracts) into natural scholarly prose by hand-style editing - hedging claims, adding subtle critique, breaking uniform sentence structure and rhythm, cutting vague surface-level filler, and flagging claims that need a citation. Also explains how AI detectors score text (perplexity, burstiness, uniform syntax, overused transitions, safe vocabulary, shallow coherence, corpus matching) and audits a passage for those signals. Use whenever the user says "humanise/humanize this", "make this sound less like ChatGPT", "this got flagged as AI", "rewrite in my own words", "make my writing sound more academic/natural", asks why text reads as AI-written, or pastes a paragraph that reads like default LLM output and wants it improved - even if they don't name the skill. Not for blogs/marketing copy (different rules) and never for inventing sources.
---

# Academic Humanizer

Method from Dr Kriukow's tutorial "AI Detector Bypass - Learn to Manually Humanise AI content" (YouTube `LDEBs9Qw1aU`, 2025-04-25, 16:53), analysed with ReelBrief. Core claim of the video: **swapping "AI words" does not work - structure does.** A ChatGPT paragraph scored 100% AI; after the manual edits below it scored 0% (Scribbr free detector, ~92 words).

The goal of this skill is better scholarly writing that reflects the author's own understanding. Lower detector scores are a side effect of that, not the target.

## Ground rules

1. **No humaniser tools, no synonym spinning.** They degrade quality ("completely useless" - the video). Edit meaning and structure, not just words.
2. **Never invent citations.** The video drops in "(Jackson, 2020)" as a made-up demo. Do not do that. Where a claim needs support, insert `[CITATION NEEDED: <what kind of source>]` and tell the user. Keep the user's real citations exactly as given.
3. **Preserve meaning and facts.** Simplify and cut, but never add findings, numbers or claims the source text and user didn't give.
4. **Academic register only.** Ignore blog-style "humanising" advice (humour, personal anecdotes, deliberate inconsistency, open endings). The academic bar is higher.
5. **Integrity.** If the context suggests submitting work for assessment, add one short line reminding the user to follow their institution's AI-use and disclosure policy. Don't lecture beyond that.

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

**C. Vary openings and syntax (most important; apply everywhere).** AI starts sentences the same way ("This study...", "This shows...", "It is important...") and keeps similar length, beats and even syllable counts. Break it:
- Introductory/dependent clause first: "As low self-assessed English skills are believed to..."
- Inversion / fronting: "Central to this argument is the notion of..."
- Contrastive reversal: "Low self-esteem, on the other hand, may..."
- Mix one long, slightly heavier sentence with a short one. Slight clumsiness is acceptable; uniform polish is the tell.

**D. Kill the "X and Y" / triplet rhythm.** AI lists two or three items in almost every sentence ("linguistic competence and overall well-being", "social, educational and professional contexts"). Keep one list per paragraph at most; collapse or cut the rest.

**E. Cut surface-level filler.** Delete or compress phrases that sound meaningful but add nothing ("it is important to consider all perspectives", vague context lists, restated conclusions). If a sentence repeats the previous one's point, merge them. Shorter is usually better.

**F. Thin out transitions and safe vocabulary.** Reduce stacked connectors (*therefore, moreover, furthermore, additionally, in conclusion*) and stock AI vocabulary (*crucial, pivotal, delve, intricate, multifaceted, foster, underscore, landscape, navigate, plays a vital role*). Replace with plain, precise words or restructure so the logic is implicit. Word swaps alone are not enough - do this together with C.

**G. Flag citations.** Any empirical or contested claim without a source gets `[CITATION NEEDED: ...]`.

### 4. Final pass
Read the revised paragraph aloud-style and check:
- [ ] No two consecutive sentences share the same opening type or similar length
- [ ] At most one list; no repeated "A and B" endings
- [ ] Claims hedged; at least one evaluative/critical move where the content allows
- [ ] No invented sources; all `[CITATION NEEDED]` markers listed for the user
- [ ] Meaning preserved; nothing new asserted
- [ ] Still formal academic register

### 5. Deliver
Return, in this order:
1. **Revised text** (clean, ready to paste).
2. **What changed** - 3-6 bullets naming the moves used (A-G) with one example each.
3. **Citations to add** - list of markers, if any.
4. Optionally, if the user asked to learn: a short note on which habit to practise next time.

If the user wants to learn rather than receive a rewrite, do steps 1-3 interactively: show the audit, rewrite the first sentence with them, then let them try the next one and give feedback.

## Worked example
Full before/after from the video, with each edit annotated: [references/worked-example.md](references/worked-example.md).

## Notes on detectors
- Detectors are probabilistic and disagree with each other; non-native English writers' own text is often wrongly flagged. A score is not proof either way.
- The video re-checks with a free detector after editing. If the user wants that, suggest they run it themselves; don't loop rewrites purely to chase a number - that drifts toward spinning and hurts quality (ground rule 1).
