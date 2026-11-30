# Scoring the roadmap when nearly all capacity is committed to customers

| | |
|---|---|
| **Problem** | Almost all engineering capacity was already promised to named customers, and two parts of the business each brought their own top priorities, against room for about three at a time. |
| **Solution** | I introduced a weighted scorecard that counted delivery confidence as much as business value, with an open executive override, and a separate ideas list where requests expired without the detail to score them. |
| **Impact** | The business got one scored ranking of the roadmap, put in priority order each quarter and shared with the wider business, with a score on every piece of planned work. It did not produce one agreed order: both sides kept their own priorities, and that conflict was still open when I left. |
| **What it shows** | Making trade-offs visible with no spare capacity, and recognising when the real problem is incentives rather than process. |

**Where:** a restaurant ordering and payments platform, part of a large UK software group.
**When:** 2025, over about one month.
**My role:** product lead for kiosk and online ordering. I designed the scorecard and the process for sorting new requests, set the first scores with business leaders, and built the six-month roadmap with the engineering leads.

## 1. The problem, and how I found it

### Planning a quarter with no slack

I found the problem while planning the next six months. I put the squads' quarters on one board (a squad is a cross-functional delivery team). Four squads carried the roadmap each quarter, a fifth was held for maintenance and security, and a further squad was reserved for one large customer's bespoke build. Almost everything else was already allocated to named customer work, and there was no easy way to deliver faster without adding people.

### Two lists, room for three

After the platform joined the software group, two parts of the business set priorities separately. Sales and commercial brought one top five, and product and proposition brought another. The team could handle about three priorities at a time.

I asked three questions of the plan:

- **Was there room to absorb a new commitment?** No. Pulling one payment integration forward for a large customer would have meant dropping one of four other commitments.
- **Could requests be compared fairly?** Not as they arrived. Most came from sales and customer success, and many lacked the detail to judge them: the size of the problem, how many customers shared it, or a deadline.
- **Was there a shared way to decide?** No. Each side ranked against its own goals.

The problem statement: with capacity fully committed, every new request displaced an existing promise, and the business had no shared, visible way to decide which promise should give way.

## 2. The solution, and how I chose it

### The constraint

The ranking had to work with the information requests arrived with, and the executive who owned the business had to keep the final say.

### Options I weighed

| Option | For | Against |
|---|---|---|
| Carry on as now, ranking case by case in planning meetings | No new process; leaders keep full control | Each side keeps ranking against its own goals, so there is still no shared order |
| Adopt RICE as it stands (reach, impact, confidence, effort) | Familiar and easy to explain | Reach and effort estimates were missing for many requests; no credit for work that pays back across products |
| A weighted scorecard adapted from RICE, with an open executive override | One consistent ranking that protects existing commitments and rewards reusable work | Needs discipline to score every item; the weights are a judgement call |

### The decision

I chose the adapted scorecard and set the first scores in prioritisation calls with business leaders. Every request was scored on four criteria:

- **Business impact.** Revenue, fit with strategy, and strength of customer demand.
- **Feasibility.** Confidence that the current team can deliver it with current skills and technology. It scored confidence, not time estimates.
- **Strategic value.** Whether the work can be reused across products or makes the next similar build faster.
- **Timing.** Why now: a contract date, a renewal or a regulatory deadline.

Feasibility counted as much as impact, because the main risk was failing to deliver what we had already promised.

Four rules sat around the scores:

- **The override is open.** The executive could push any item to the top regardless of score, and every override created knock-on constraints that the plan had to show.
- **Churn claims need evidence.** A claim that a customer would leave only raised the score once someone had evidence for it.
- **Ideas stay apart from the roadmap.** New requests went into a separate ideas list. An idea reached the roadmap only when it was promoted to an epic (a large piece of planned work) or added to one.
- **Ideas expire.** Anything left waiting for more detail for 60 days, or waiting for proven demand for 90 days, was archived. Bugs already worked this way.

```mermaid
flowchart TD
    A["Request from sales or<br/>customer success"] --> B["Ideas list"]
    B --> C{"Enough detail<br/>to score?"}
    C -->|"No"| D["More detail required"]
    D -->|"60 days, no answer"| X["Archived"]
    C -->|"Yes"| E["Scored on four criteria"]
    E --> F["Weekly recommendations digest"]
    F --> G{"Executive review"}
    G -->|"Agree"| H["Promote to epic<br/>or decline"]
    G -->|"Override"| I["Knock-on effects<br/>shown in the plan"]
    I --> H
    H --> J["Committed roadmap"]
    E -->|"No proven demand"| K["Needs demand"]
    K -->|"90 days"| X
```

### How it ran

- **One ranked board.** Every epic carried its score on the card. Squads took work from the top, grouping similar work within a quarter to limit switching between unrelated tasks.
- **A weekly digest.** The executive sorted new ideas, and every Wednesday an automated message went to the product team, the executive and the commercial lead with new recommendations, ageing items, request volume, acceptance rate and recurring themes. Leaders could flag an item before decisions reached the wider business, and the team agreed that meetings would cover only the disputed items.
- **Sorting requests in practice.** In the first session:
  - A request to enter a new overseas market went back to sales for a stronger case, including whether it would open wider sales. Local privacy law would have changed our data-protection responsibilities in a way that needed legal review before any build.
  - A request to publish menus to kiosks automatically was simple to build but isolated to a narrow set of customers, as an irritation with no effect on service. It went back for detail on how long the manual step took and how often menus changed.
  - A request to set meal times per store was a valid problem with a risky solution, since per-store settings make faults harder to trace across large estates. It went back to the customer to explain the underlying need.

## 3. Impact

### What the business gained

This outcome is qualitative.

- **One visible ranking.** The roadmap was put in priority order each quarter on the scorecard and shared with the wider business, with a score on every epic.
- **A place for every request.** The ideas list had an owner, a weekly rhythm and an expiry rule, designed so stakeholders could see where their request stood.

### Measured

- **Coverage:** every kiosk and online-ordering epic on the board carried a score.

### What it did not fix

The scorecard ranked the work, but it did not produce one agreed order. Both sides kept their own top priorities, the team carried both, and the conflict was still open when I left.

### Not yet known at handover

- **Whether delivery dates held better.** I left before a full quarter had run on the new process.

## What I'd do differently

- **Fix the incentives before building the process.** A scorecard cannot settle a disagreement about goals. I would now push in the first weeks for one accountable owner, or one shared goal across both sides, before investing in ranking tools.
- **Have both sides score together from the start.** I proposed a group scoring exercise for later sessions. I would now run it first, with both sides in the room, so the ranking belongs to them as much as to product.
