# What AI detectors look at

From the video section "How do AI detectors work?" (00:00-04:06). Use this list for the audit step. Most important first.

| # | Signal | What it means | How it shows in AI text | Fix (SKILL.md move) |
|---|---|---|---|---|
| 1 | **Burstiness** | Variation in sentence length, structure and word choice | Sentences of near-identical length, beat count, even syllable count | C, D |
| 2 | **Sentence structure & grammar** | Consistency and polish | Grammatically flawless, statistically *too* consistent; same openings ("This study...", "It is important...") | C |
| 3 | **Perplexity** | How "surprised" a language model is by the text | Each next word is the most probable one; human text is less predictable | C, F, E |
| 4 | **Favourite words & repetition** | Reused words, phrases, sentence frames | Same phrase or frame recurs within a paragraph | F, C |
| 5 | **Transitions** | Connector use | Overuse of *therefore, however, moreover, in conclusion* | F |
| 6 | **Vocabulary / word choice** | "Safe" register | Avoids rare or colloquial words; predictable word sequences | F |
| 7 | **Coherence & depth** | Real argument vs surface meaning | Statements that sound meaningful but are there "for the sake of it"; lacks originality and argumentation | E, B |
| 8 | **Corpus comparison** | Match against large databases of known AI and human language | Phrasing that closely matches typical model output | Whole rewrite from understanding (Workflow step 1) |

## Key insight
People assume replacing ChatGPT's favourite words makes text undetectable, then are surprised it is still flagged. If you pick one factor, it is **structure** - introduce variation in it.

## Why academic rules differ
Online "humanise" guides recommend humour, personal anecdotes, inconsistency and open endings. Those apply to blogs and everyday language, not academic writing. In academic text the human markers are instead: hedging, critique, evaluative stance, varied syntax, and precise references.

## Overlaps worth knowing
- Hedging and critique are not tricks - they are already expected in academic writing. AI rarely does them, so adding them improves the text *and* its human signal.
- Signals 4, 5 and 6 overlap heavily (favourite expressions = overused transitions = safe vocabulary).
