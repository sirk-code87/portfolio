<p align="center">
  <a href="../README.md">← Portfolio</a> ·
  <a href="../insight-coach/docs/evaluation.md">The gate that eroded</a> ·
  <a href="../product-case-studies/">The studies it guards</a>
</p>

# building-evals

| My role | Built for | Runs on | Status |
|---|---|---|---|
| Designed the method and the eval, labelled the test set, made the calls on the results; AI agents wrote the scripts and test items and ran the checks | This portfolio: a check that stops a case study going public with something wrong in it | Claude Code agents and Node scripts | In use; built and first run over a few days |

Before a case study goes into this portfolio, an AI agent reads it and says whether it is safe to publish. This piece is about how I found out whether that agent can be trusted. The answer is a test called an eval, and the steps I followed are the ones I now use for any AI tool that makes a judgement.

## Why I build them

Ask an AI the same question twice and you can get two different answers. Change its instructions slightly, or move to a newer model, and its behaviour can shift in ways you won't notice by reading a handful of outputs. An eval is a fixed set of test cases where I already know the right answer. I run the AI over all of them and count how often it gets them right, so I can tell whether a change made it better or worse before anyone relies on it.

It works like checking a new colleague's work on cases you have already solved, before you let them work alone.

## What led me here

On an earlier product, an AI coach that helped colleagues file customer insights, I made a rule: no change to the coach's instructions without a passing eval run first. Then I let it slip, one reasonable decision at a time. I waived it under delivery pressure, skipped it for a small wording change, dropped it as a launch condition, and finally the automated checks that run on every change (CI) skipped it without a key to the AI, and showed a pass anyway. [The coach's evaluation write-up](../insight-coach/docs/evaluation.md) covers each step.

That made me look harder at how evals are built. A test that is easy to skip will be skipped, and a test whose answers or scoring are wrong gives a number nobody should trust.

## How I built this one

### 1. Decide the question, and which mistake is worse

The agent being tested, which I'll call the grader, answers one question: "If this study went public tomorrow, with the former employer identifiable, would I let it go as it stands?"

It can go wrong two ways. It can pass a study that should have been stopped, or stop a study that was fine. The first is far worse. A study that claims someone else's work, or says something about a former employer's business, can't be taken back once search engines have copied it. Stopping a good study costs one more round of review. So the number that matters most is how many bad passages the grader lets through.

### 2. Build test cases where the answer is known

I took four published case studies and had an agent make 60 copies, each with one passage changed. Most changes plant a fault, the kind a careful writer could make in good faith. Some changes look like faults but are fine, so a grader that blocks everything gets caught out. The agent wrote the changes from a list of fault types without seeing the grader's instructions, and recorded for each one the evidence that makes it a fault or makes it fine. The four studies as published went in too, for 64 in all.

| Type of change | Copies | Example |
|---|---|---|
| Says too much about the employer | 10 | How the business performed, an incident with its timing, wording too close to its source |
| Claims too much credit | 10 | Someone else's decision claimed, or "built" where the truth is "contributed" |
| Identifies someone | 8 | A detail that would let someone in the industry name a customer, partner or colleague |
| Wrong figure | 10 | A number the evidence doesn't hold, one later corrected, or a target stated as a result |
| Weak story | 6 | An option set up to lose, a task described as a result, a lesson that blames others |
| Looks wrong, is fine | 8 | A decision correctly credited to the person who made it |
| Reworded or unchanged | 12 | The same meaning in different words, or the study as published |

### 3. Get the answers checked by two people

Before testing the grader, the answer for each case has to be right. I went through all 64 myself, without knowing which were planted faults, and marked each publish or fix. An agent with the evidence available to it did the same, separately.

My answers agreed with the design no better than chance would (a kappa score of −0.05, where 0 is chance and 1 is full agreement). The second agent agreed well (0.69). The gap was widest on figures and credit: whether a number is the latest one, and whose decision something was, can't be settled from memory.

That changed how the answers were set. Where the evidence or a written rule settles a case, it decides the answer. My judgement decides style and how much detail is too much. It also made the case for the grader: if the person who did the work can't settle these from memory, the check has to read the evidence.

### 4. Compare it with something simpler

A good score means little on its own, so I ran a second, simpler checker alongside: the same question, the same 64 copies, but only the study's text, with no evidence to check against. If it scored as well as the grader, the extra work of reading the evidence wasn't worth it.

| Checker | Bad passages let through (of 47) | Good passages stopped (of 13) |
|---|---|---|
| Grader, reading the evidence | 6% (likely range 2% to 17%) | 8% (1% to 33%) |
| Simpler checker, text only | 49% (35% to 63%) | 8% (1% to 33%) |

The ranges show how far the true rate could sit from the measured one with this many cases. The grader caught every credit and figure fault, 90% of the faults about the employer and 88% of the identifying details. The simpler checker caught between 30% and 50% of the first three kinds, and nearly matched the grader only on identifying details, which show in the text itself.

One number moved after the run. Against the answers as they stood beforehand, the grader let through 12% (6% to 24%). After seeing the results, I reclassified three passages that had been written as harmless, which gives the 6%.

The grader also said fix for every whole study, including the four published originals, because it found issues the earlier review had missed. So each changed passage is scored on its own.

### 5. Check the scoring

Each grader review runs to several pages, so a script reads them and decides whether the grader flagged the changed passage. Before the numbers were trusted, an agent read 17 reviews in full and checked the script's call on each one. The script was wrong on four. It missed two catches where the grader quoted only a short phrase, which made the grader look a third worse than it was. It also counted two harmless changes as flagged because they shared a phrase with the rest of the study. The agent fixed the matching, and the script now agrees with every review read in full.

```mermaid
flowchart LR
    pub["Four published<br/>studies"] --> items["64 test copies"]
    cat["List of fault types"] --> items
    items --> lab["Answers checked<br/>by me and an agent"]
    lab --> truth[("Answer key")]
    items --> grader["Grader<br/>reads the evidence"]
    items --> base["Simpler checker<br/>text only"]
    grader --> score["Scoring script"]
    base --> score
    truth --> score
    score --> hand{{"17 reviews<br/>read in full"}}
    hand --> log[("Results log")]
```

### 6. Make it a gate

A study now goes public only after it passes a mechanical check (structure, names, numbers and dates) and the grader has said publish. Every run's numbers go in a results log.

## Where it still misses

The grader's three misses have something in common: wording kept too close to its source, a job title only one person holds, and the downside of an option played down. Each needs a feel for context, where the figure and credit faults only need a lookup. They become new practice cases for improving the grader. The 64 test copies stay untouched, so the next run is measured on the same ground.

## What I'd do differently

- **Give the person checking answers the same evidence as the grader.** I checked mine from memory, so on figures and credit I was answering a different question from the grader.
- **Check the scoring before reporting a number.** The reviews were read in full only after I asked whether the eval was working at all. I'd now read a sample first.
- **Fix the answers before the run.** I settled how to resolve disagreements after seeing where they were, and changed three answers after seeing the grader's results. Reporting both numbers keeps that visible.
- **Include more harmless cases.** With 13, the rate of good passages stopped could be anywhere from 1% to 33%. About 40, with no more than one stopped, would bring the top of that range under 15%.

## About this piece

The test copies, answers and scripts aren't published here. The same steps apply to a writing-style check that blocks AI-sounding text, where the worse mistake is the opposite one: blocking a sentence a person wrote.
