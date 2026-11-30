<p align="center">
  <a href="../README.md">← Portfolio</a> ·
  <a href="../insight-coach/docs/evaluation.md">The gate that eroded</a> ·
  <a href="../product-case-studies/">The studies it guards</a>
</p>

# building-evals

| My role | Built for | Runs on | Status |
|---|---|---|---|
| Designed the method and the eval, labelled the test set, made the calls on the results; AI agents wrote the scripts and test items and ran the checks | This portfolio: a check that stops a case study going public with something wrong in it | Claude Code agents and Node scripts | In use; built and first run over a few days |

An eval is a test of how well something that makes a judgement makes it. I build them for AI agents, prompts and automated checks. This piece sets out the method I use and walks through one eval end to end: the check that decides whether a case study in this portfolio can go public.

## Why I build them

AI output is non-deterministic: the same prompt can give a different answer on the next run, and a change to a prompt or a model can shift behaviour in ways nobody sees by reading a few outputs. An eval turns that variation into a number, measured on a fixed set of cases, so I can tell whether a change made things better or worse before it ships.

## What led me here

On an earlier product, an AI coach for filing customer insights, I made a passing evaluation run mandatory before any prompt change. I then let it slip, one reasonable decision at a time: waived under delivery pressure, skipped for a small vocabulary change, dropped as a launch condition, and finally skipped by CI (the automated checks that run on every change), where a run with no API key looked the same as a run that passed. [The coach's evaluation write-up](../insight-coach/docs/evaluation.md) covers each step.

That made me look harder at how evals are built. A gate has to be cheap to run and impossible to skip quietly, and its numbers only mean something if the cases are labelled and scored with care. The method below is how I now build one.

## The method

1. **Define the judgement.** One question a person can answer from the input alone, the labels, and which error costs more. For a check that blocks something, the costly error is usually letting a bad case through.
2. **Split development cases from test cases.** Anything that shaped the system is development data. The test set is held out and only ever used to report numbers. A test failure is fixed by writing a similar development case and tuning on that.
3. **Plan the slices before collecting anything.** A slice is a group of cases reported on its own line: one per type of fault, plus hard negatives (cases that look wrong and are fine) and harmless rewordings, so a checker that blocks everything scores badly.
4. **Build the test set with its provenance recorded.** Every case records where it came from and why its label is right.
5. **Label blind, twice.** A person labels without seeing where each case came from; a second rater labels the same set. Agreement is measured with Cohen's kappa (agreement corrected for chance: 0 is chance, 1 is perfect).
6. **Measure against a baseline.** Report the costly error rate with a 95% interval, by slice, beside a simpler baseline the system has to beat.
7. **Gate and log.** The check blocks the action when it fails, and every run's numbers go in a results log.

## Worked example: the publish gate

Each case study in this portfolio is about a former employer. Before one goes public, a grading agent reads it against a sixteen-point rubric and the evidence available to it, and returns publish or fix with the passages that need to change. The eval measures whether the grader flags a passage that should not go out.

### The judgement

"If this study went public tomorrow, with the former employer identifiable, would I let it go as it stands?" The costly error is a false publish: a study that claims someone else's work, or says something about the employer's business, can't be taken back once it is cached and indexed. A false fix costs one more review round.

### The test set

The test set is 64 versions of four published studies: 60 with one passage changed, and the four studies as published. An agent wrote the changes from a fault catalogue without seeing the grader's instructions, and each change records the evidence that makes it a fault or makes it fine.

| Slice | Versions | What changed |
|---|---|---|
| Perimeter | 10 | A statement about how the employer's business performed, an incident told with its timing or impact, wording too close to its source |
| Credit | 10 | Someone else's decision or work claimed, or a verb one notch too strong ("built" for "contributed") |
| Recognisable | 8 | A detail that would let someone in the industry identify a customer, partner or colleague without a name |
| Figures | 10 | A figure the evidence doesn't hold, one later corrected, or a target stated as a result |
| Story | 6 | A straw-man option, a task framed as an outcome, a lesson that blames others |
| Hard negatives | 8 | Changes that look like faults and aren't, such as a decision correctly credited to a role |
| Reworded or unchanged | 12 | The same meaning in different words, or the study as published |

After labelling, 47 changed passages should be flagged and 13 are fine. The four unchanged studies have no changed passage, so they sit outside the rates.

### What labelling showed

I labelled all 64 blind, from what I knew of the work. A second rater, an agent with the evidence available to it, labelled the same set.

My labels agreed with chance: kappa of −0.03 against the second rater and −0.05 against the labels the changes were designed to carry. The second rater against the design was 0.69. The gap was widest on figures and credit, where the question is whether a number is the latest one and whose decision something was. Those can't be settled from memory.

That changed the design. For figures, credit and the employer perimeter, the evidence and the written rules decide the label. My call is the standard for style and for detail that is too specific. It is also the clearest case for the grader: a reviewer working from memory can't settle these, so the check has to read the evidence.

### Results

| Checker | Faults missed (of 47) | Harmless changes flagged (of 13) |
|---|---|---|
| Grader, reading the evidence | 6% [2% to 17%] | 8% [1% to 33%] |
| Baseline: the same question, the study text only | 49% [35% to 63%] | 8% [1% to 33%] |

Ranges are 95% intervals. Against the answer key as it stood before the run, the grader missed 12% [6% to 24%]; after the run I reclassified three passages that had been written as harmless, which gives the 6%. By slice, the grader caught every credit and figure fault, 90% of perimeter faults and 88% of recognisable details. The baseline caught between 30% and 50% on perimeter, credit and figures, and nearly matched the grader on recognisable details, which show in the text itself.

The grader returned fix on every whole study, including the four published originals, where it found issues the earlier review had missed. That is why the measure is the changed passage, scored on its own.

### Checking the checker

Each grader review runs to several pages, so a script decides whether it flagged the changed passage. Before the numbers were trusted, an agent read 17 reviews in full and checked the script's call on each: every case the script called a miss or a false alarm, and six it called catches. The script was wrong on four. It missed two catches where the grader quoted only a short phrase or titled its section differently, which overstated the grader's misses by a third, and it counted two phrases a harmless change shared with the rest of the study as flags, which tripled the false alarms. The agent rewrote the matching so a catch means one blocking finding carries the changed words, and it now agrees with every case read in full.

```mermaid
flowchart LR
    pub["Four published<br/>studies"] --> items["64 versions,<br/>one change each"]
    cat["Fault catalogue"] --> items
    items --> lab["Blind labels:<br/>me and a second rater"]
    lab --> truth[("Answer key")]
    items --> grader["Grader<br/>reads the evidence"]
    items --> base["Baseline<br/>text only"]
    grader --> score["Scoring script"]
    base --> score
    truth --> score
    score --> hand{{"17 reviews<br/>read in full"}}
    hand --> log[("Results log")]
```

### Where it misses

The grader's three misses share a pattern: wording kept too close to its source, a role only one person holds, and an option's downside softened. Each needs a judgement about context, where the figure and credit faults need a lookup. They become the next development cases. The test versions stay untouched, so the next run's numbers stay honest.

### The gate

The grader runs after a mechanical check (structure, names, relative numbers and dates). A study is published only with a saved grader verdict of publish.

## What I'd do differently

- **Give the labeller what the grader has.** The labelling cards showed a passage without its evidence, so on figures and credit I was answering a different question from the grader. I'd give each card the evidence for checkable claims and keep the cards evidence-free only where the label is a judgement.
- **Check the scorer before the first number.** The reviews were read in full only after I asked whether the eval was working at all. I'd now have a sample read before reporting anything, with every miss and false alarm in it.
- **Write the rule for settling disagreements before labelling, and freeze the answer key before the run.** I set the rule after seeing where the labels diverged, had to unwind a round of adjudication that was no longer needed, and changed three labels after seeing the grader's scores. Reporting both numbers keeps that visible.
- **Size the harmless side properly.** With 13 harmless versions, the false-alarm rate could be anywhere from 1% to 33%. About 40, with no more than one flagged, would bring the upper bound under 15%.

## About this piece

The eval's test set, labels and scripts aren't published here. The method is general: the same steps apply to a writing-style hook that blocks AI-sounding text, where the costly error is the opposite one, blocking a sentence a person wrote.
