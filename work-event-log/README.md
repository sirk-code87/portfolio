<p align="center">
  <a href="../README.md">← Portfolio</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/contract.md">The event contract</a> ·
  <a href="../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md">Why it exists</a>
</p>

# work-event-log

| My role | Built for | Runs on | Status |
|---|---|---|---|
| Designed the layer, set its rules and made the calls; AI agents wrote the scripts and tests under my review | My weekly report to leadership, and the daily plan that protects my weekly commitments | Node scripts, Claude Code skills and agents, an Obsidian vault | First built inside [pm-agent-os](../pm-agent-os/); since built again as a template for any company, with 84 tests passing on invented data |

Most of my work leaves a trace: a decision recorded, a task closed, a code change merged, an outcome agreed in a meeting. The work-event log captures each one as a single short, factual line at the moment it happens. My weekly report reads from it, and so does the morning plan that protects time for the week's commitments. This piece covers how it works: the event format that every part builds against, what writes to the log, what reads it, and the weekly loop that ties them together.

## Why it exists

My first AI-drafted weekly report summarised daily notes that were themselves AI summaries. An audit found invented figures and verbs that grew at each step, so "discussed" became "agreed". [Decision record 0001](../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md) covers the audit and the choice I made: capture facts once, where they happen, and build the report only from those facts.

## How it works

```mermaid
flowchart LR
    s1["Working session"] --> helper
    s2["Weekly status<br/>I dictate"] --> helper
    s3["Decision note saved"] --> helper
    s4["Meeting processed"] --> helper
    s5["Task created or done"] --> helper
    s6["Code merged"] --> helper
    s7["Chat and email I sent"] --> helper
    helper{{"One helper<br/>checks every event"}} --> log[("Event log<br/>lines only added")]
    s2 --> focus[("This week's<br/>focus projects")]
    log --> report["Weekly report"]
    focus --> report
    focus --> morning["Morning plan"]
```

The log has three layers, each with one job.

- **Capture.** Scripts, skills and a hook (a check that runs automatically when a decision note is saved) each write events through one shared helper. The helper checks every event against the agreed fields and refuses any that don't fit, so a malformed event never reaches the log.
- **Store.** One file where lines are only ever added. Past months move to an archive. A watermark, the time of the last event already reported, means each report reads only what is new.
- **Consume.** The weekly report and the morning plan read the log. Code decides what goes where. A model writes the sentences, and a second model that never saw the drafting checks them.

## The event

Every event is one line with the same fields. This one is invented:

```json
{
  "schema_version": 1,
  "ts": "2030-03-04T09:10:00+00:00",
  "source": "project-status",
  "type": "status-update",
  "polarity": "blocker",
  "significance": "notable",
  "project": "[[Example Project]]",
  "summary": "Paused the supplier integration until the test account is approved",
  "refs": ["decisions/example-decision.md"]
}
```

Three fields do most of the work. Polarity sends the event to a report section. Significance decides whether it can reach the draft at all. The main verb in the summary is the strongest word the report may use for it, so an event that says "agreed" can never be reported as "launched". [The contract](docs/contract.md) lists every field and the rules for changing them.

## What writes to the log

| Where the work happens | What writes the event | Usual event |
|---|---|---|
| A working session | The end-of-session log, where I set the significance myself | Decisions, wins, blockers |
| The weekly status update | The status skill, from my dictation | Status updates |
| A decision note | The hook that runs when the note is saved | Decisions |
| A meeting | The end-of-day meeting step | Meeting outcomes |
| Tasks | A script that reads each task's created and completed dates | Tasks created and completed |
| Code | A script that checks GitHub for merged pull requests | Merges |
| Chat and email | One adapter per tool, then an end-of-day model that picks what counts | Depends on the message |

Two rules keep the log honest. Each kind of fact has one writer: meeting processing leaves decisions to the decision hook, so a decision is never counted twice. And the chat and email adapters only fetch what I wrote, because other people's claims are theirs to report.

## The significance bar

An event counts as notable when it moves something forward or puts it at risk, and the effect reaches past my own desk: to money or an outcome, to another team or a customer, or to a date someone is relying on. Everything else is routine, and a borderline case is treated as routine. I chose that bias on purpose. A notable event logged as routine costs me one click to promote it from the candidates list. An inflated one costs the reader's trust in the whole report.

I set the bar myself for events I log by hand. For saved decisions and code merges a smaller model applies it, and with no model available the event is logged as routine. Task events are always routine.

## What reads the log

### The weekly report

Code makes every selection, in fixed steps. It takes the events since the watermark, groups them under the week's focus projects, routes them by polarity, keeps the notable ones and applies a source gate. Under the source gate, only my dictated status can headline a win. Automatic wins stay underneath it as supporting evidence. I added the gate after the first live run, where about 68% of the draft came from mechanical events such as code merges while my dictated updates were 8% of the log. Problems route whatever their source, so a blocker found by a script still reaches the report.

A model then writes the sentences under three rules: no verb stronger than its event, plain English a reader outside product can follow, and every clause traced to an event. A checker that starts with no access to the drafting compares the draft with the events and lists anything they don't support. The watermark moves only when I approve the report.

A continuity check compares each project's line with its previous two weeks. It sorts verbs into four tiers (exploring, progressed, settled, done) and flags three patterns: the same words as last week, "done" last week but "exploring" now, and two weeks of exploring followed by "done" with no event in between that settles it. It only flags, and I decide each one.

### The weekly loop

The status update does a second job: it sets the week's three to five focus projects. Each morning the start-of-day routine looks for a focus project with no recorded work that week and proposes one protected hour on the calendar for it. When I run the report, any focus project with no events and no protected hour is pointed out to me, outside the report. So a weekly commitment is defended each morning and accounted for each week. [The architecture page](docs/architecture.md#2-the-weekly-loop) has the full sequence.

## The template rebuild

I built a new version as a template for any company, on the same design rules. The choices that differ between companies are settings:

- **Tool slots.** The chat, email, code and product tools are named in one table and swapped there.
- **One adapter interface.** Each adapter fetches only my own messages, skips anything already logged, works out how far back to look from the last event it logged, trims message text, and hands a list of candidates to the end-of-day step. Running it twice logs nothing twice.
- **A timezone setting**, so an event near midnight lands in the right week.
- **Invented test data.** The report's test file must cover eight cases, from an automatic win the source gate must demote to an event at the watermark that must be left out.

The first build had 32 capture tests and 16 report tests. The template has 84, across the capture scripts, the adapters, the decision hook and the report's selection code.

Measured: the rules behave as written, on invented data. Not yet measured: whether the report skills draft a report I would send, at a company where they haven't run.

## What I'd do differently

- **Gate on who logged an event from the start.** I first defined significance by what an event says. The first live run showed that who logged it matters as much, and the source gate belonged in the first design.
- **Build the report's eval with the report.** The test data proves the routing rules. It can't show that a drafted report reads true. At my next company I'll score each draft against the reports I actually send, from the first week.
- **Log decisions from the folder they live in.** Decision events come from a hook on the save, so a decision note written any other way logs nothing. A daily scan of the decisions folder would catch every route.

## About this piece

This folder documents the design: architecture, the event contract and lessons. The template and its code are private.
