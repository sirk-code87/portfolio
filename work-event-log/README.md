<p align="center">
  <a href="../README.md">← Portfolio</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/contract.md">The event contract</a> ·
  <a href="../pm-agent-os/docs/decisions/0007-atomic-decision-records.md">Atomic records</a> ·
  <a href="../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md">The report that started it</a>
</p>

# work-event-log

| My role | Built for | Runs on | Status |
|---|---|---|---|
| Product owner and designer: set the problem, the record types, the rules and the trade-offs; AI agents wrote the scripts and tests under my review | Anyone who needs to know what product work decided, risked, left open or got done: leadership, steering groups, project teams, and the AI agents working alongside me | Obsidian notes with fixed properties, Node scripts, Claude Code skills and agents | First built inside [pm-agent-os](../pm-agent-os/); since built again as a template for any company, with 84 tests passing on invented data |

Product work produces small facts all day. A decision gets made in a call. Someone names a risk. A question comes up that nobody owns. A piece of work gets finished. Most of these facts live in chat threads and people's heads, and every report, steering pre-read and status update rebuilds them from scratch.

I built a layer that captures each fact once, as its own small structured item, at the moment it happens. Any part of the business can then draw on the same facts: a project page, a risk review, the weekly report to leadership, or an AI agent deciding whether something is settled.

## The problem

Two failures showed me the facts needed their own structure.

- **Facts that couldn't be found.** Decisions sat in one log file per project and risks in one register per project. Neither could be searched across projects. An agent reading a log couldn't tell an agreed decision from a proposal, and a confident AI draft reads like a decision. [Decision record 0007](../pm-agent-os/docs/decisions/0007-atomic-decision-records.md) covers this one.
- **Facts that grew in the retelling.** My AI-drafted weekly report summarised daily notes that were themselves summaries. An audit found invented figures and verbs that grew at each step, so "discussed" became "agreed". [Decision record 0001](../pm-agent-os/docs/decisions/0001-event-log-over-summarise-twice.md) covers that one.

Both had the same cause. Each consumer rebuilt the facts its own way, from prose, and lost the link to where they came from.

## Capture once, surface anywhere

The layer has two shapes that work together.

- **Records** hold the thing itself and its current state. Each is one note with fixed properties, so it can be filtered, linked and checked.
- **Events** hold the moment something changed. Each is one line added to a log, pointing back at its record.

| Record | What it holds | Written when |
|---|---|---|
| Work log | What I did in a working session | At the end of each session |
| Decision | What was decided, who decided it, and how hard it is to undo | The moment it is made, in a session or a meeting |
| Risk | Likelihood and impact before and after treatment, an owner, a review date | When a gap that changes the business's risk profile surfaces |
| Open question | An owner, what would close it, a review date | When an unknown starts to gate a decision or delivery |
| Status update | My dictated state for each project | Weekly |
| Lesson | A correction an agent should not need twice | When I correct an agent |

Capture rides on work I already do. Records are written by the end-of-session log, the end-of-day routine and meeting processing. Events are written by those same steps, plus a hook that runs when a decision note is saved and scripts that watch tasks and code merges.

## Who draws on it

| Consumer | What it takes |
|---|---|
| Project pages | Live views of the project's own decisions, risks and open questions, plus a dated activity log |
| Steering pre-reads and stakeholder updates | Risks by severity, and the questions that gate a decision |
| The weekly report to leadership | The events since the last report, picked by code and worded by a model that may not claim more than an event says |
| The morning plan | The week's focus projects, checked against tasks and project activity, so one hour can be protected for any with no work yet |
| The weekly status update | Each project's previous two updates and the events since, to catch stale or contradictory lines |
| AI agents | The decision record to cite before saying something was decided. Without one, it is a proposal |

## The product decisions

1. **One fact, one item, one writer.** A decision is its own note and its own event, written by one step. Nothing is counted twice, and every consumer reads the same item. The trade-off is many small files to keep valid, so note-format checks run on every write.
2. **Record how settled a fact is, as well as the fact.** A decision names who made it and whether it is a one-way or two-way door, and the door type sets how much evidence it needs. Anything without a decision record is marked proposed, opinion or unknown. Agents could then act on reversible defaults and stop at irreversible ones.
3. **Capture where the work happens.** A record that needs a separate habit to maintain decays within weeks. Every writer is attached to something I was doing anyway.
4. **Lean towards leaving things out.** An event counts as notable only when it moves something forward or puts it at risk, and the effect reaches past my own desk: to money or an outcome, to another team or a customer, or to a date someone relies on. A borderline case is routine. A missed event costs one click to promote. An inflated one costs the reader's trust.
5. **Each consumer selects with code and words with a model.** The weekly report picks its content by fixed rules on each event's fields. A model writes the sentences, and a second model that never saw the drafting checks every clause against the events. The verb in each event's summary caps how strongly any consumer may describe it.
6. **The owner's voice leads anything leadership reads.** In the report's first live run, about 68% of the draft came from mechanical events such as code merges, while my dictated status updates were 8% of the log. Now only my dictated status can headline a win, automatic events sit underneath as evidence, and problems surface whatever their source.

## How it works

```mermaid
flowchart LR
    subgraph capture["Where work happens"]
        c1["Working session"]
        c2["Meeting"]
        c3["End of day"]
        c4["Weekly status"]
        c5["Tasks and code"]
    end
    capture --> rec[("Records<br/>decisions, risks, questions,<br/>work logs, lessons")]
    capture --> log[("Event log<br/>one line per change")]
    log -. points to .-> rec
    rec --> hub["Project pages"]
    rec --> steer["Steering pre-reads"]
    rec --> agents["AI agents"]
    log --> report["Weekly report"]
    rec --> morning["Morning plan"]
    log --> status["Status update"]
```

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

Polarity picks the report section. Significance decides whether it can reach a report. The summary's main verb caps how strongly any consumer may describe it. The references lead back to the record. [The contract](docs/contract.md) covers every field and who writes what. [The architecture page](docs/architecture.md) shows how the weekly report picks its content, and how the weekly loop runs.

## What changed

- Decisions, risks and questions became searchable across every project, and each project page shows its own live.
- Agents went ahead on reversible defaults marked as proposed, and stopped at irreversible steps until I authorised them.
- The weekly report moved onto the event log. Later drafts show the checker cutting figures with no event behind them, and a quiet week reads "Clean week" with nothing invented to fill it.
- Every pipeline I built afterwards started from a log or a ledger.

## Taking it to the next company

I built a new version as a template for any company, on the same design rules. The record types, their properties and the event contract carry over. The choices that differ between companies are settings, and each work tool plugs in through one adapter written to a shared interface. Its 84 tests run on invented data.

Not yet measured: whether the consumers built on the template produce output I would send, at a company where they haven't run.

## What I'd do differently

- **Design the records and the events as one model from the start.** I built the event log for the weekly report, then gave decisions, risks and questions their own records about a month later. Designed together, a new risk or a closed question would have been an event too. Today only the records hold them.
- **Gate on who logged an event from the start.** I first judged events by what they said. The first live run showed that who logged them matters as much.
- **Build each consumer's eval with the consumer.** Invented test data proves the routing rules. It can't show that a drafted report reads true. At my next company I'll score each draft against what I actually send, from the first week.

## About this piece

This folder documents the design: the record types, the product decisions, the architecture and the event contract. The template and its code are private.
