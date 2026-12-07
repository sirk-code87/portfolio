<p align="center">
  <a href="../README.md">← work-event-log</a> ·
  <a href="architecture.md">Architecture</a>
</p>

# The event contract

The contract is the agreed set of fields for an event. It is versioned. Writers and readers are built against the same version, and a change to either side follows the rules below.

## Fields

| Field | What it holds | Why it is there |
|---|---|---|
| Version | The contract version the line follows | Lets a reader refuse a line it doesn't understand |
| Identifier | A unique identifier | Unique, even for two events in the same second |
| Time | When it happened, with its timezone | The only field the report's date window reads |
| Source | Which writer logged it | Drives the source gate |
| Type | What happened, from a short fixed list | Lets the report and the morning plan tell decisions from tasks and merges |
| Polarity | Whether the event is good news, neutral, or a problem the reader must see | Picks the report section |
| Significance | A three-step weight, from everyday activity to a change that opens or closes a workstream | Decides whether the event can reach the draft |
| Project | A link to a project note, or empty | Groups events under the week's focus projects |
| Summary | One factual sentence | Its main verb caps how strongly the report may describe the event |
| References | Links back to the source: a note, a pull request, a message | Traces every clause to its origin, and stops the same item being logged twice |

An event with no project still counts. It goes to the report's candidates list, where I can promote it.

## Changing the contract

Adding a value keeps the version, because every existing line still passes. Renaming or removing anything bumps the version and changes both sides. The report routes on a few fields, so a new source needs no change to the report. One helper writes every event, and its test checks that it agrees with the contract.

## Who writes what

| Source | Writer | How significance is set |
|---|---|---|
| Session log | The end-of-session skill | By me, during the session |
| Project status | The weekly status skill | By me, from my dictation |
| Decision log | A hook that runs when a decision note is saved | A smaller model applies the bar |
| Meeting | The end-of-day meeting step | The model processing the meeting |
| Note processing | The skill that files loose notes | Always routine |
| Task | A script that reads each task's created and completed dates | Always routine |
| Code | A script that checks GitHub for merged pull requests | A smaller model applies the bar |
| Chat, email | One adapter per tool, then the end-of-day judge | The judge |
| Product tool | An adapter, if the company's product tool is worth capturing | A smaller model applies the bar |

A fact gets one writer. Meeting and note processing don't log the decisions or tasks they find, because the decision hook and the task script already do.

## The adapter interface

An adapter turns one company tool into candidate events. Swapping a chat or email tool means writing one adapter, and nothing else in the layer changes. Each adapter:

1. Fetches only what I wrote: my messages, my sent mail.
2. Gives every item a reference that starts with the tool's name. The reference is the check for duplicates, so a rerun is safe.
3. Works out how far back to look from the newest event already logged for its source, within a set minimum and maximum. A missed day is caught on the next run.
4. Keeps message bodies out. A subject and a short extract are enough.
5. Prints a ranked list of candidates and writes nothing. The end-of-day judge decides which become events.
6. Takes its network call as a setting, so its tests never touch the real tool.

Credentials come from the environment, never from the vault.

## What the report reads besides the log

| Record | Written by | Holds |
|---|---|---|
| Watermark | The report, after I approve it | The time of the last event reported |
| Focus set | The weekly status skill | The week's three to five projects and my one-line state for each |
| Report history | The report, after I approve it | One line per project per week, for the continuity check |
| Protected hours | The morning plan, once the calendar event exists | One line per hour placed |
| Leave | By hand or from the calendar | Leave dates, so a week away doesn't read as neglect |

## Test data

The report's tests run on an invented log with one case per routing rule, from demotion by the source gate to the watermark boundary. Every test event passes the same check as a real one. Project and repository names are invented.
