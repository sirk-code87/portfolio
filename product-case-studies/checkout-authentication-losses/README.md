# Killing my own quick win: 3DS exemptions

| | |
|---|---|
| **Problem** | Guests were failing the extra bank check at checkout. I had proposed a quick win: change a setting so more payments could skip the check. Nobody had yet worked out what it was worth. |
| **Solution** | I worked out how much money it could bring back, to decide whether it deserved a place on the roadmap. No exemption setting could recover the loss, so I killed it. |
| **Impact** | Killed in four days and closed in about a month, before any work was scheduled. Counting money rather than cards, guests who retried won back only about a third of the lost value, and the rest was judged not worth further work. The business kept that time for other things. |
| **What it shows** | Killing my own idea on evidence before it reached the roadmap. |

**Where:** a UK hospitality commerce company (luxury hotels and spas), booking engine and voucher checkout on Stripe.
**When:** 2026, over about one month.
**My role:** Head of Product, and product lead for payments. I proposed the quick win, worked out what it was worth, made the call to kill it, and extended the measurement specification.

## 1. The problem, and how I found it

### My own quick win, not yet sized

Guests were failing 3D Secure (3DS), the extra bank check some card payments need, and abandoning their purchases. The check shows the guest a challenge: a bank screen asking them to confirm the payment, often with a code. My hypothesis was that we did nothing to manage how often payments were sent to the check, and that managing it could raise our authorisation rate, the share of payments the bank approves.

Strong Customer Authentication (SCA), the UK and EU rule behind the check, allows exemptions: in some cases a payment can skip it. Asking for more exemptions would mean fewer guests see a challenge, and it looked like a simple settings change, so I proposed it as a likely quick win. I assumed skipping the check would not add chargebacks (a chargeback is a cardholder's bank taking a payment back, usually over fraud).

### Questions I put to the data

I measured the loss from Stripe's payment data and checked each step of the idea against Stripe's documentation and the UK rules. I ran much of the analysis with AI agents and checked their working.

- **Where is the loss?** In two checkouts, the booking engine and the voucher product, which shared one set of Stripe settings. The voucher product held nearly two thirds of the value. Any exemption change would be a single setting covering both, with no code to write.
- **Is there a setting left to change?** Stripe was already managing how often payments were sent to the check. Every sterling card payment ran on Stripe's automatic setting, under which Stripe asks for every exemption the rules allow. The main exemption depends on fraud levels, and Stripe requests it based on its own fraud figures, so it was never ours to request.
- **Who carries the fraud risk?** When a payment passes 3DS, any fraud loss moves from the business to the guest's bank. This is called the liability shift. With an exemption the check is skipped, so the shift never applies, and any fraud on that payment comes back to the business as a chargeback. The chargeback risk depended on the fraud rate.
- **How much of the value could an exemption reach?** Exemptions based on payment size only exist below set value limits. About half of the failing value sat above the highest UK limit, where no setting can skip the check.
- **Do guests come back anyway?** Just over half of the failing cards went on to pay for something, which made the problem look as if it fixed itself. Counted in money over a two-week sample, retries won back only about a third (36%), because the cards that recovered were mostly small payments. In the booking engine, none of the original bookings went through, and nearly two in three of those guests never came back.
- **Why did each challenge fail?** The data could not say. A failed challenge happens before the bank approves the payment, so Stripe records no charge, and both kinds of failure show the same error. Only the guest's browser can tell a guest who gave up from a bank that said no.

No exemption setting could reach the loss: Stripe already used every exemption on offer, and half the value sat above the limits. Most of the money stayed lost after retries, and nobody could yet say how much of it came from guests giving up at the challenge, the only part a better checkout could win back.

## 2. The solution, and how I chose it

### The constraint

The bigger option left, an easier challenge step, could not be sized from the data we had.

### Options I weighed

| Option | For | Against |
|---|---|---|
| Ask for exemptions more aggressively | One setting, no code, covers both checkouts | Stripe already asks for every eligible one; about half the value sits above the limits; each exemption gives up the liability shift |
| Relax our own fraud-screening rules that ask for a challenge | In our control, no code | Reaches only the challenges our rules ask for, a share still to be read from Stripe's reports |
| Charge the card later, without the guest present | Avoids the challenge at checkout | At most about 15% of the value above the middle value limit, realistically far less; needed new work to recognise returning customers and change checkout |
| Park it and rely on guests retrying | No cost | Retries won back only about a third of the value |
| Measure the challenge step in the browser | Tells a guest who gave up from a bank that said no, so the recoverable share can be sized | Building it in two separate systems before any money comes back |

### The decision

Within four days I concluded that exemptions could not fix the problem, and I killed the idea. The head of payments and the engineering team knew about the investigation and were potentially preparing work for it, so I took the finding to them and updated the wider leadership team. I recommended measuring the challenge step instead. The setting was already in use, charging later was a large build for a small share, and parking it ignored the two thirds of value that retries never won back. Measurement would size the bigger remaining option, and it added no fraud risk.

I extended the specification for an existing idea in the booking engine's list of future work: tracking what happens at the challenge, so a guest who gave up can be told apart from a bank that said no. I specified the voucher version as a proposed follow-on. Charging later stayed open as a separate question, outside this project.

About a month in, I checked the value limits against the current UK rules and found I had taken the middle of three limits for the highest. On the same two-week sample, the share of failing value within the limits rose from about 6% to just under half. The decision held, because the reasons that decided it were different: Stripe already asked for every exemption, and each one moves fraud risk onto the business. I closed the project on that basis with a written assessment of which exemptions the business could use, and who requests each one. After the project closed, the business weighed further work against the money it might save, judged it not worth the risk, and dropped the measurement.

```mermaid
flowchart TD
    A["Payments failing<br/>the bank check"] --> B{"Can a setting<br/>skip the check?"}
    B -->|"Above the value limits<br/>about half the value"| C["No exemption by amount"]
    B -->|"Within the limits"| D["Stripe already asks;<br/>still challenged"]
    C --> E{"Why did the<br/>challenge fail?"}
    D --> E
    E -->|"Guest gave up"| F["Recoverable with an<br/>easier challenge step"]
    E -->|"Bank said no"| G["Not recoverable"]
    E -->|"Payment data can't tell"| H["Measure the challenge<br/>in the browser"]
    H --> F
    H --> G
```

## 3. Impact

### What the business gained

This outcome is qualitative.

- **No further work on exemptions.** The quick win was ruled out before any work was scheduled. The written assessment put the reasons on record: which exemptions the business could use, and who requests each one.
- **The remaining loss, weighed.** Counted in money, most of the loss stayed lost, but what a better checkout might win back was judged not worth the risk of further work.

### Measured

- **Speed:** the quick win was disproved in four days, and the project closed in about a month.

### Not yet known at handover

- **How many challenges our own fraud rules asked for.** Stripe reports why each challenge was requested; that report was still to be read.
- **Cards issued outside the UK and the European Economic Area (EEA).** SCA does not apply to them, so part of the loss labelled as failed bank checks may need a different fix. Its share was not yet measured.

## What I'd do differently

- **Ask what settings exist beyond the platform's default.** On the first day I found every payment ran Stripe's automatic setting and that it already asked for eligible exemptions, but it took four days to see there was no more aggressive setting to move to. I'd now check which settings exist beyond a default before counting on one of them.
- **Read every limit in the rules before relying on one.** I took the middle limit for the highest, and for a month the case for stopping rested on the wrong reason. The decision survived because other reasons decided it. I now write down which reason decides a case and test each one separately.
- **Count money, over a long period, from the start.** My first loss figure came from two weeks above the longer-run average, and the first retry figure counted cards, which nearly parked a problem that was mostly unrecovered. I'd now fix the period and count every figure in money before quoting it.
