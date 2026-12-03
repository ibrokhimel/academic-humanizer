# academic-humanizer

A [Claude](https://claude.com) skill that revises AI-assisted or AI-sounding **academic text** (thesis chapters, literature reviews, essays, abstracts) into natural scholarly prose, by hand-style editing rather than synonym spinning.

Built from Dr Kriukow's tutorial [AI Detector Bypass - Learn to Manually Humanise AI content](https://youtu.be/LDEBs9Qw1aU), analysed with [ReelBrief](https://github.com/ibrokhimel/reelbrief). Its core claim: swapping ChatGPT's favourite words doesn't work; **structure** does.

## What it does

1. Audits a passage against eight signals AI detectors use: burstiness, uniform sentence structure, perplexity, repeated phrasing, overused transitions, safe vocabulary, shallow coherence, corpus matching.
2. Rewrites sentence by sentence while judging the paragraph as a whole:
   - **A** hedges absolute claims (*can, may, is believed to*)
   - **B** adds subtle critique and evaluative stance
   - **C** varies sentence openings and syntax (dependent clauses, inversion, fronting)
   - **D** breaks the repeated "A and B" / triplet rhythm
   - **E** cuts surface-level filler
   - **F** thins out stock transitions and vocabulary
   - **G** flags claims that need a source
3. Returns the revised text, a short change log, and a list of citations to add.

It never invents references. Where a claim needs support it inserts `[CITATION NEEDED: ...]`. It aims at better writing, not at chasing a detector score, and reminds the user to follow their institution's AI-use policy when the text is for assessment.

## Layout

```
SKILL.md                         workflow, moves A-G, checklist, output format
references/detection-signals.md  what detectors measure and which move fixes each
references/worked-example.md     the video's 100% -> 0% paragraph, edit by edit
```

## Install

```bash
git clone https://github.com/ibrokhimel/academic-humanizer ~/.claude/skills/academic-humanizer
```

Then ask Claude things like "humanise this paragraph", "this got flagged as AI", or "why does this read like ChatGPT?".
