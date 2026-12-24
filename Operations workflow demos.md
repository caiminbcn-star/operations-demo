[Caimin Ma](#overview)

[Overview](#overview) [Cases](#cases) [Inventory](#inventory) [Weekly reportReport](#reporting)[Case study](#case-study)

Synthetic data

# Three operations workflows you can run

Case management, inventory planning and weekly reporting. Each works the same way: the system prepares, and nothing crosses the pink line until a person decides.

**This is purely a demo.** It illustrates AI-assisted operations work I have done, with all confidential company information left out. It was rebuilt from scratch with invented data, and it differs substantially from the real internal systems.

The system prepares People decide

[Case management Open **3** new messages read **2** category suggestions the system is sure about **4** cases waiting for a person to triage or claim **40** history entries kept](#cases) [Inventory planning Open **6** products forecast from 12 weeks of sales **4** order suggestions, each with its arithmetic **4** orders waiting for approval **0** decisions logged](#inventory) [Weekly report Open **23** rows read from three trackers **6** exceptions found by the checks **6** exceptions a person has to settle **0** corrections logged](#reporting)

## Try these first

### Case management

Open a new case and confirm or correct the suggested category. Then move the clock forward a day and see what becomes overdue and who it is escalated to.

[Open cases](#cases)

### Inventory planning

Pick the yoga mat and read the order calculation line by line. Change the quantity, give a reason, and see why it needs a second approver.

[Open inventory](#inventory)

### Weekly report

Resolve the exceptions in the three trackers, or break a number yourself. The report stays a draft until a person approves it.

[Open the weekly report](#reporting)

# Case management

Every case has an owner, a target time and a history. What you see and can do depends on your role.

Synthetic data: the people, messages and products are invented.

Acting as

Demo clock: **Thu 14 Jan, 13:00**

8 cases are overdue. The oldest is 2045, 40 h late. 3 new messages have waited more than 4 h for triage.

### Manager dashboard

**12** open

**8** overdue

**1** no owner

**1** escalated to me

No category suggestions reviewed yet. 3 new messages waiting for triage.

### Open cases by owner

Mara **3**

Theo **3**

Lin **2**

No owner **1**

overdue

### Open cases by category

Delivery **2**

Returns **2**

Product quality **3**

Billing **2**

## Due times

24 h ago now 24 h 48 h 72 h

Search this queue

- **2050 My yoga mat smells very strong and the surface…** Waiting 29 h Received Wed 13 Jan, 07:48
- **2051 The courier left my parcel with a neighbour I …** Waiting 28 h Received Wed 13 Jan, 08:18
- **2052 Hello, I already wrote last week and nobody an…** Waiting 28 h Received Wed 13 Jan, 08:36

Create a new case

Customer message The lamp arrived with a cracked base and it smells of burning when I switch it on

**Suggested category: Product quality**, 96% sure. Words behind it: smells, lamp, cracked, burning.

Suggested priority: urgent, because the message mentions "burning", a safety word.

How the category suggestion works

A small text classifier (naive Bayes) runs in this page. It learned from 48 invented messages and compares the words in a new message with the words in each category. If it is less than 60% sure, it makes no suggestion and a person chooses.

Checked on 16 other invented messages it had not seen: it made 13 suggestions, 13 of them right, and left 3 to a person. That shows the mechanism works. It says nothing about accuracy on real messages.

## 2050 New message

Waiting 29 h

“My yoga mat smells very strong and the surface is peeling after two days.”

**Suggested category: Product quality**, 93% sure. Words behind it: smells, mat, strong, surface.

Suggested priority: normal, because the message mentions "peeling".

Category

Priority

### History

- Wed 13 Jan, 07:48, System Case created

# Inventory planning

Each suggestion shows its arithmetic. A planner approves, changes or rejects it, and larger orders need a second person.

Synthetic data: sales, stock and prices are invented.

Acting as

Service level

Demand change: **0%**

Supplier delay: **none**

## 4 orders suggested, worth €4,711. None approved yet.

| Product | In stock | Incoming | Lead time | Weeks of cover | Suggested order | Decision |
| --- | --- | --- | --- | --- | --- | --- |
|  | 210 | 120 in wk 2 | 4 wk | 3.9 | **120** | To review |
|  | 260 | none | 6 wk | 10.6 | **0** | No order |
|  | 340 | 200 in wk 7 | 5 wk | 3.7 | **250** | Check data |
|  | 420 | 150 in wk 3 | 4 wk | 18.9 | **0** | No order |
|  | 130 | none | 7 wk | 2.2 | **340** | To review |
|  | 180 | 300 in wk 1 | 3 wk | 3.6 | **250** | Check data |

## Yoga mat 5 mm

DM-105, €9.80 per unit

| Forecast for 8 weeks trend line, about 57.8 a week. Covers 7 weeks of lead time and 1 week until the next review. | 462 |
| --- | --- |
| Safety stock 1.64 × 1.6 units of weekly variation × √8, for a 95% service level | + 8 |
| Stock needed | 470 |
| In stock now | − 130 |
| Arriving in time Nothing is on the way | − 0 |
| Shortfall | 340 |
| Suggested order Rounded up to packs of 10, minimum order 60. €3,332. | 340 |

How the forecast method was chosen

Each method predicted the last four known weeks from the weeks before them. The smallest average miss wins:

- 8-week average: 8.3 units a week
- weighted to recent weeks: 6.3 units a week
- trend line: 1.5 units a week, **used**

### Weekly sales, then projected stock

**White line**: stock with an order of 340. **Pink line**: without it. Pink blocks mark weeks with nothing to sell.

Runs out in week 3 A normal order arrives in week 7. Ordering today does not close that gap, so a faster delivery is worth asking for.

### Decision

Order quantity 340

Reason

A reason is required if you change or reject the suggestion. Packs of 10.

## Decision log

No decisions yet. Approvals, changes and rejections will be listed here with a name and a reason.

# Weekly report

Three teams keep three different trackers. The page reads them, checks them and drafts one report. A person resolves the exceptions and approves the result.

Synthetic data: every figure is invented. The errors were added on purpose.

**23** rows read from 3 trackers

**1** number format fixed automatically

**6** exceptions for a person to settle

**Draft** cannot be approved yet

## Exceptions

- Orders, Thu 07 Jan: this day appears twice. Both rows are identical.
- Support, Sat 2027-01-09: Closed is -9. A count cannot be negative.
- Support, Sun 2027-01-10: First reply (h) is empty.
- Deliveries, Sun 03/01/2027: the date is outside the reporting week, 4 to 10 January.
- Deliveries, Sun 10/01/2027: 14 late out of 11 parcels is impossible. The page cannot tell which number is wrong.
- Parcels shipped (261) and orders kept (313) differ by 17%. The limit is 15%. Settle the other exceptions first, because this one may solve itself.

Checks that run on every change

- Every date is inside the reporting week
- Each day appears once, and no day is missing
- No empty cells, and every value is a number
- Counts are never negative
- Late parcels never exceed shipped parcels
- Parcels shipped match orders kept within 15% (now 17%)

## Correction log

- Automatic Orders, Wed 06 Jan: read 1.284,50 as 1,284.50

## Weekly operations report

Draft, 6 open

Week of 4 to 10 January 2027. Synthetic data.

| Measure | This week | Last week | Change |
| --- | --- | --- | --- |
| Orders | **329** | 262 | +25.6% |
| Revenue | **€8,980** | €7,015 | +28.0% |
| Average order value | **€27.29** | €26.78 | +1.9% |
| Cancelled orders | **4.9%** | 4.2% | +0.7 pts |
| Support tickets in | **117** | 104 | +12.5% |
| Support tickets closed | **84** | 108 | −22.2% |
| Average first reply | **6.0 h** | 5.4 h | +11.8% |
| Parcels on time | **87.0%** | 94.1% | −7.1 pts |
| Damaged parcels | **0.8%** | 1.3% | −0.5 pts |

Pink underline: an open exception affects this figure.

### Orders per day

41 Mon

38 Tue

45 Wed

88 Thu

52 Fri

36 Sat

29 Sun

### What changed

- The support backlog grew by 33 tickets: 117 came in and 84 were closed.
- Revenue rose 28.0% on 25.6% more orders.
- The first reply took 6.0 h on average, against 5.4 h last week.
- 87.0% of parcels were on time, against 94.1% last week.

## Trackers

Edit any cell and the checks run again.

### Orders Sales team

| Day | Orders | Units | Revenue € | Cancelled |
| --- | --- | --- | --- | --- |
| 04 Jan | 41 | 58 | 1102.40 | 2 |
| 05 Jan | 38 | 55 | 1047.10 | 1 |
| 06 Jan | 45 | 66 | 1.284,50 | 3 |
| 07 Jan | 44 | 63 | 1198.30 | 2 |
| 07 Jan | 44 | 63 | 1198.30 | 2 |
| 08 Jan | 52 | 77 | 1466.90 | 4 |
| 09 Jan | 36 | 49 | 921.60 | 1 |
| 10 Jan | 29 | 40 | 760.80 | 1 |

### Support Support team

| Date | Tickets in | Closed | First reply (h) |
| --- | --- | --- | --- |
| 2027-01-04 | 18 | 15 | 5.2 |
| 2027-01-05 | 16 | 17 | 4.6 |
| 2027-01-06 | 21 | 16 | 6.1 |
| 2027-01-07 | 19 | 20 | 5.0 |
| 2027-01-08 | 23 | 18 | 7.4 |
| 2027-01-09 | 11 | -9 | 8.3 |
| 2027-01-10 | 9 | 7 |  |

### Deliveries Warehouse team

| Ship date | Parcels | Late | Damaged |
| --- | --- | --- | --- |
| 03/01/2027 | 12 | 1 | 0 |
| 04/01/2027 | 39 | 3 | 0 |
| 05/01/2027 | 37 | 2 | 1 |
| 06/01/2027 | 41 | 4 | 0 |
| 07/01/2027 | 43 | 3 | 1 |
| 08/01/2027 | 48 | 5 | 0 |
| 09/01/2027 | 30 | 2 | 0 |
| 10/01/2027 | 11 | 14 | 0 |

# Case study: from scattered trackers to checked workflows

The tools I work on are internal and cannot be shared, so I had these ideas rebuilt from scratch with synthetic data. This page covers the problem, my part, what is in use and how I would measure impact.

## The problem

Many growing operations teams run on spreadsheets, chat threads and memory. That works until volume rises. Then three things tend to happen:

- Cases lose their owner, and nobody notices until the customer asks again.
- Reorder decisions depend on one person's judgement, and the reasoning is not written down.
- The weekly report takes a long time to assemble, and errors are found after it has been sent.

## My role

I work as the process owner, not as a software engineer. An AI coding assistant writes the code. My part is to decide what it should do and to check that it does it:

- **Requirements:** who uses each tool, what each role can see and do, and which steps need a person's approval.
- **Validation:** which errors the tool must catch, what counts as a correct result, and what should happen when the input is wrong.
- **Review:** checking the output and sending corrections back.

## What is in use, and what is a prototype

| Area | Status | What that means |
| --- | --- | --- |
| **Weekly KPI reporting** | Deployed | In use for regular reporting. |
| **Case management** | Prototype | Built to test the workflow. Not a production system. |
| **Inventory planning** | Prototype | Built to test the logic. It does not place orders. |
| **This demo** | Rebuilt | New code and synthetic data. It contains no code, data or rules from any employer. |

## How this demo differs from the real systems

The gap is large. The data here is invented, the rules are generic, nothing connects to a company system, and a reload clears everything. The demo shows how I approach a workflow. It does not show how the real systems look or work.

## How impact would be measured

I claim no results here, because synthetic data cannot show any. In a real rollout I would record a baseline first, change one workflow at a time, and compare.

| Workflow | What to measure | Baseline | Warning sign |
| --- | --- | --- | --- |
| **Cases** | Share of cases overdue, time to first owner | Two weeks of timestamps before launch | More cases reopened after closing |
| **Inventory** | Days out of stock, weeks of cover, forecast error | Suggestions run beside manual planning for one full lead time | Planners change most suggestions |
| **Reporting** | Hours per report, corrections after sending | Time log for the last four reports | Exceptions accepted without a note |

## Where AI helps, and where it does not decide

- **It suggests.** A small classifier proposes a category for each new case and shows the words behind it. When it is unsure, it says so. A language model could take over this step on real messages, behind the same threshold and the same human check.
- **It builds.** An AI coding assistant wrote the code for this demo.
- **It does not decide.** Order quantities and KPIs use plain arithmetic that anyone can check. Approvals stay with people.

## What it would take at scale

This demo runs in one browser and forgets everything on reload. A live version would need permissions enforced on a server, a permanent audit log, direct connections to the source systems, monitoring of overdue rates and suggestion accuracy, a manual fallback when the classifier is down, and a retention policy for customer messages.

Portfolio demo by [Caimin Ma](https://www.linkedin.com/in/caimin-ma-860036267/). It is not a real company system. All names, products, prices and figures are synthetic. Typeface: Hanken Grotesk, SIL Open Font License.