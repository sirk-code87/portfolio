<p align="center">
  <a href="../README.md">← Portfolio</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/contract.md">The event contract</a> ·
  <a href="../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md">Why it exists</a>
</p>

# work-event-log

| My role | Built for | Runs on | Status |
|---|---|---|---|
| Product owner and designer: set the problem, the rules and the trade-offs; AI agents wrote the scripts and tests under my review | The leadership team reading my weekly report, and me as the person accountable for it | Node scripts, Claude Code skills and agents, an Obsidian vault | First built inside [pm-agent-os](../pm-agent-os/), where it became the live path for the report; since built again as a template for any company, with 84 tests passing on invented data |

A weekly report to leadership is a product with a demanding customer. The leadership team uses it to see what moved, what is stuck and where they need to step in. Every claim in it has to be one they can act on. I treated the report that way when AI drafting started to break that trust, and the work-event log is what I built: every piece of my work captured once, as a fact, when it happens, with the report built only from those facts.

## The problem

My first AI-drafted report summarised daily notes that were themselves AI summaries. When I audited a draft against its sources, the highest-stakes lines were the least reliable: figures that appeared nowhere, two topics merged into one, old news reported as new, and verbs that grew at each step, so "discussed" became "agreed". [Decision record 0001](../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md) covers the audit.

A report like that costs more than a correction. Once a reader finds one inflated line, they discount every line. Tighter instructions to the model couldn't fix it, because each summary lost the link to its source. The fix had to be structural.

## Who it serves

| User | What they need from it |
|---|---|
| The leadership team | Claims they can act on, written in plain English. Problems raised in the week they bite. A clear ask when they need to decide something |
| Me | No extra admin to feed it. My own words leading the report. A check that the week's commitments got real time |

The second row matters as much as the first. A record that needs a separate habit to keep up decays within weeks, so capture had to ride on work I was already doing.

## The product decisions

1. **Capture facts at the source, once.** Each event is written when the work happens: a decision saved, a task closed, a code change merged, a meeting processed. It's one factual sentence linked back to where it came from. The trade-off is coverage: anything not logged is invisible to the report. I accepted that, because a short true report serves the reader better than a full doubtful one, and the gap pushed me to make decision logging a habit.
2. **Lean towards leaving things out.** An event counts as notable only when it moves something forward or puts it at risk, and the effect reaches past my own desk: to money or an outcome, to another team or a customer, or to a date someone is relying on. A borderline case is routine. A notable event logged as routine costs me one click to promote. An inflated one costs the reader's trust in the whole report.
3. **Code picks and the model only words it.** Selection is a fixed set of rules on each event's fields, so the same week always gives the same skeleton. The model writes the sentences under a verb ceiling: no clause may claim more than its event says. A second model, which never saw the drafting, checks every clause against the events.
4. **The owner's voice leads.** After the first live run, about 68% of the draft came from mechanical events such as code merges, while my dictated status updates were 8% of the log. The report read like a changelog. I added a source gate: only my dictated status can headline a win, and automatic wins sit underneath it as evidence. Problems still surface whatever their source.
5. **Make the report an accountability tool as well as a record.** The weekly status update also names three to five focus projects. Each morning, the daily plan proposes one protected hour for a focus project with no work yet that week. At report time, a commitment with no work and no protected hour is raised with me before the report goes out.
6. **Nothing is final until I approve it.** A continuity check flags a project whose line repeats last week's, contradicts it, or jumps to "done" with nothing in between. I decide each flag. The record of what has been reported moves only when I approve, so a rejected draft changes nothing.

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

- **Capture.** Scripts, skills and a hook (a check that runs automatically when a decision note is saved) write events through one shared helper. The helper refuses any event that doesn't match the agreed fields, so a malformed event never reaches the log. Each kind of fact has one writer, so nothing is counted twice. The chat and email adapters fetch only what I wrote, because other people's claims are theirs to report.
- **Store.** One file where lines are only ever added. A watermark, the time of the last event already reported, means each report reads only what is new.
- **Consume.** The weekly report and the morning plan. [The architecture page](docs/architecture.md) shows how the report picks, and the weekly loop in sequence.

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

Polarity picks the report section, significance decides whether the event can reach the draft, and the summary's main verb caps how strongly the report may describe it. [The contract](docs/contract.md) covers every field, who writes what, and the rules for changing it.

## What changed

- The report moved onto the log and stayed there. Later drafts show the checker cutting figures that had no event behind them.
- Five agents that scanned notes and email at report time were retired, along with the daily-note dependency that let inflation in.
- A quiet week now produces a short report that says "Clean week" and "Nothing to escalate". The report never invents a problem to fill a section.
- Every pipeline I built afterwards started from a log or a ledger.

Measured: the first build passed 32 capture tests and 16 report tests, and was built and tested in under a week. Not yet measured: report fidelity as a number. The evidence is the checker's cuts and my own review of each draft.

## Taking it to the next company

I built a new version as a template for any company, on the same design rules. The choices that differ between companies are settings, and each work tool plugs in through one adapter written to a shared interface. Its 84 tests run on invented data, with one case per routing rule.

Not yet measured: whether the template's report skills draft a report I would send, at a company where they haven't run.

## What I'd do differently

- **Gate on who logged an event from the start.** I first defined significance by what an event says. The first live run showed that who logged it matters as much, and the source gate belonged in the first design.
- **Build the report's eval with the report.** The test data proves the routing rules. It can't show that a drafted report reads true. At my next company I'll score each draft against the reports I actually send, from the first week.
- **Log decisions from the folder they live in.** Decision events come from a hook on the save, so a decision note written any other way logs nothing. A daily scan of the decisions folder would catch every route.

## About this piece

This folder documents the design: the product decisions, the architecture, the event contract and lessons. The template and its code are private.
