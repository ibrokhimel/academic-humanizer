# What AI detectors look at

From the video section "How do AI detectors work?" (00:00-04:06), supplemented with findings from quiron (illien-dev), humanize-ai-writing (haidrrrry), and ClaudeHumanizer (pshort05). Use this list for the audit step. Most important first.

## Two types of detector

| Type | How it works | Can editing fix it? |
|---|---|---|
| **Perplexity-based** (ZeroGPT, GPTZero) | Measures how predictable each token is against a language model. AI text has low perplexity (high predictability). | **No**, if the text was generated from scratch. **Yes**, if a human wrote the draft and AI only edited it. |
| **Structure-based** (Scribbr, some Turnitin modes) | Looks at burstiness, sentence patterns, vocabulary clusters, stylistic signals. | **Yes**. The moves in SKILL.md target these signals. |

## Signal table

| # | Signal | What it means | How it shows in AI text | Fix (SKILL.md move) |
|---|---|---|---|---|
| 1 | **Burstiness** | Variation in sentence length, structure and word choice | Sentences of near-identical length, beat count, even syllable count | C, D |
| 2 | **Sentence structure & grammar** | Consistency and polish | Grammatically flawless, statistically *too* consistent; same openings ("This study...", "It is important...") | C |
| 3 | **Perplexity** | How "surprised" a language model is by the text | Each next word is the most probable one; human text is less predictable | Cannot be fixed by editing alone when text is AI-generated |
| 4 | **Favourite words & repetition** | Reused words, phrases, sentence frames | Same phrase or frame recurs within a paragraph; also: synonym cycling instead of natural word repetition | F, C, "humans repeat" rule |
| 5 | **Transitions** | Connector use | Overuse of *therefore, however, moreover, in conclusion* | F |
| 6 | **Vocabulary / word choice** | "Safe" register | Avoids rare or colloquial words; predictable word sequences; banned-list words (delve, foster, pivotal, etc.) | F, banned list |
| 7 | **Coherence & depth** | Real argument vs surface meaning | Statements that sound meaningful but are there "for the sake of it"; lacks originality and argumentation | E, B |
| 8 | **Corpus comparison** | Match against large databases of known AI and human language | Phrasing that closely matches typical model output | Whole rewrite from understanding (Workflow step 1) |

## Additional tells (from GitHub research)

| Tell | Description | Fix |
|---|---|---|
| **Em dashes** | AI overuses — (em dash). Known detector signal. | H: rewrite with comma, period, colon, parentheses |
| **Synonym cycling** | AI uses a different word for the same thing every sentence ("system... platform... infrastructure..."). Humans repeat. | "Humans repeat" rule |
| **Triplet rhythm** | AI auto-groups into three ("fast, reliable, and scalable"). Humans use the count the meaning needs. | D |
| **Present-participle padding** | AI ends sentences with vague -ing clauses ("...highlighting its importance"). | Cut them |
| **Negative parallelism** | "Not just X, but Y" / "Not only... but also". AI construction. | Make the positive claim directly |
| **Inflated copulas** | "Serves as", "stands as", "functions as" instead of "is". | I: use plain "is/are/has" |
| **Hollow conclusions** | "In conclusion", "Overall", "Ultimately" followed by a restatement. | J: stop on the last real point |
| **Fake significance** | "Plays a vital role", "marks a pivotal moment", "leaves an indelible mark". | Cut or state what the thing does plainly |

## Key insight

People assume replacing ChatGPT's favourite words makes text undetectable, then are surprised it is still flagged. If you pick one factor, it is **structure** - introduce variation in it. But even perfect structure cannot change the token-probability distribution of AI-generated text, which is what perplexity-based detectors read.

**The strongest defence is to write first, edit second.** A human draft edited by AI reads as human. AI text styled to look human still reads as AI at the token level.

## Why academic rules differ

Online "humanise" guides recommend humour, personal anecdotes, inconsistency and open endings. Those apply to blogs and everyday language, not academic writing. In academic text the human markers are instead: hedging, critique, evaluative stance, varied syntax, and precise references.

## Overlaps worth knowing

- Hedging and critique are not tricks - they are already expected in academic writing. AI rarely does them, so adding them improves the text *and* its human signal.
- Signals 4, 5 and 6 overlap heavily (favourite expressions = overused transitions = safe vocabulary).
- High lexical diversity (many different words) is an AI marker, not a human one. Humans use the same word repeatedly when discussing the same concept.

## Free humanizer tools: tested and measured (December 2026)

| Tool | Method | ZeroGPT on factual para | ZeroGPT on argumentative para |
|---|---|---|---|
| humanizeai.io | SVO splitting, connector repetition, vocabulary simplification | 0% | 100% |
| humanizer.org | Light paraphrase, minimal restructuring | 75% | not tested |

The 0% result came from a paragraph that was mostly references and appendix pointers (low-perplexity data). The same tool scored 100% on a paragraph with economic analysis and hedging. Sentence splitting lowers structural complexity but cannot change token-level predictability in argumentative prose.

No tested tool reliably bypasses perplexity-based detectors on AI-generated text.
