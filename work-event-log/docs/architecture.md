<p align="center">
  <a href="../README.md">← work-event-log</a> ·
  <a href="contract.md">The event contract</a>
</p>

# Architecture

## 1. How the report picks

```mermaid
flowchart TD
    ev["Event since the watermark"] --> f{"Under a<br/>focus project?"}
    f -- no --> cand[("Candidates<br/>I may promote")]
    f -- yes --> s{"Notable or<br/>milestone?"}
    s -- no --> cand
    s -- yes --> p{"Blocker, miss<br/>or escalation?"}
    p -- yes --> draft["Draft section<br/>by polarity"]
    p -- no --> g{"From my<br/>dictated status?"}
    g -- yes --> draft
    g -- no --> corr["Supporting evidence<br/>under the project"]
    corr --> cand
    draft --> frame["Model writes sentences<br/>under the verb ceiling"]
    frame --> check["Fresh checker<br/>against the events"]
    check --> me["My review"]
```

Every step above the model is code, so the same log always gives the same draft skeleton. Each decision is a lookup on an event's fields: the date window, the project match, significance, polarity and source. The model's job starts after selection. It writes the wording and spots patterns across the routine events for the candidates list, labelled as its own observation. A problem under no focus project is marked for attention and listed first among the candidates, so it can't sink among the routine events. A quiet week reads "Clean week" and "Nothing to escalate". The report never invents a problem to fill a section.

## 2. The weekly loop

```mermaid
sequenceDiagram
    participant Me
    participant S as Weekly status
    participant F as Focus set
    participant M as Morning plan
    participant C as Calendar
    participant L as Event log
    participant R as Weekly report

    Me->>S: dictate each project's state
    S->>L: one status event per project
    S->>F: three to five focus projects
    loop each working morning
        M->>F: read the focus set
        M->>L: any work on each project this week?
        M->>Me: propose one hour for an untouched project
        Me->>C: accept, and the hour is booked
    end
    R->>L: events since the watermark
    R->>F: group by focus project
    R->>Me: draft, plus any project with no work and no hour
    Me->>R: approve
    R->>L: move the watermark, save each project's line
```

The status update is the spine of the week. My dictated words lead each section of the report, and the same update declares the projects I will defend time for. The morning plan judges progress by real work, such as a completed task or an entry in the project's activity log. A booked hour doesn't count as progress. It proposes one hour a day at most, never for a blocked project, and none on leave days. A rerun on the same day proposes nothing new. When the report runs, a focus project with no events and no booked hour is raised with me privately, so I can say whether it slipped or moved off the log.

## 3. Capture from chat and email

```mermaid
flowchart LR
    tool["Chat or email tool"] --> a["Adapter<br/>my messages only"]
    a --> d{"Reference<br/>already logged?"}
    d -- yes --> skip["Skipped"]
    d -- no --> c["Ranked candidates<br/>trimmed text"]
    c --> j["End-of-day judge<br/>picks and classifies"]
    j --> h{{"Helper checks<br/>the fields"}}
    h --> log[("Event log")]
```

Chat and email are the noisiest sources, so they pass through two filters. The adapter keeps only my own messages and drops anything already logged. The end-of-day judge, a model that sees the day's candidates together, decides which ones record a real change and sets polarity and significance. Run without the judge, an adapter falls back to keyword matching, which is weak on conversational text. The judge is the default route.
