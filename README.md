# Prediction market venue: a reference architecture

Author: Bao Trinh · Version 1.0 · 15 December 2026

A module-level reference design for an exchange that lists event contracts (binary and scalar outcomes, combos), with a central order book, a ledger held by the venue, and a settlement process that is separate from matching.

## Objectives

The design is judged against five objectives, in this order.

1. **Model the real event faithfully.** A contract is a model of something that happens in the world. The rule has to cover what can actually happen to that event, not only the expected ending: it is postponed, abandoned, revised, disputed, or the source stays silent. This is the hardest objective, and the next three depend on it. Paying exactly what a rule says is worth little if the rule does not describe the event.
2. **Pay exactly what the rule says, exactly once.** Every payout follows from one rule version and one recorded outcome. No retry, correction or crash can lose a payout or make it twice.
3. **Reach a final result in a known time.** Every market has a stated path and a clock from the end of trading to a final result. A delay is recorded with its reason, never silent.
4. **Be checkable from outside.** An independent party can confirm objectives 2 and 3 from the venue's records, without relying on the operator's word.
5. **Grow without changing shape.** Growth comes in three directions: more markets, new kinds of business such as new categories and contract types, and more participants. A new category is a new template, not a new system. Brokers, market makers, outcome sources and intermediaries connect at defined points and find their business processes supported, including makers being able to quote without being filled at stale prices.

Lowest possible latency is not an objective. Where it conflicts with the five above, they win.

## Status and scope

- This is an overview design. For a detailed design or an implementation built on it, contact me at https://baotrinh.com.
- It draws on three things: my experience designing and building exchange systems (a deterministic matching engine, custody integration, and a runtime monitor for ledger integrity), my own measurements of settlement on live prediction markets, and the public documentation of existing venues. Sources are listed at the end.
- It contains no proprietary material from any employer or client.
- It stays at the level of modules, state machines and invariants. Data models, wire formats and recovery procedures are deliberately out of scope.
- Nothing here is legal or regulatory advice. Which party may decide an outcome, and who may hold customer funds, depends on the licence and the jurisdiction.

## Why this is not a crypto exchange with different tickers

A spot exchange produces everything it needs internally: it decides what to list, the price comes from its own book, and a trade is its own settlement. On a prediction market all three arrive from outside.

| Input | Spot or perpetual exchange | Prediction market |
|---|---|---|
| The outcome | None. A trade settles itself; a perpetual marks to an index on a schedule. | Decided by a source outside the venue, at a time the venue does not control, and sometimes not as a clean yes or no. |
| The market | Listed by the venue, a few hundred instruments that live for years. | Created on request from templates, in very large numbers, each living hours or days. |
| The price | Formed continuously on a resting book. | Jumps when the event moves. For multi-leg contracts there is no resting book; a maker quotes on request. |

The architecture below is organised around those three entry points. Matching, wallets and APIs are close to what a crypto exchange already has, and are not the hard part.

## Modelling the event

On a crypto exchange the instrument is defined by the venue and nothing outside can contradict it. An event contract describes something the venue does not control, in words, before it happens. The architecture has to carry that description as precisely as it carries a price.

A template is complete only when it answers each of these:

1. **What is observed.** The event is reduced to something that can be read from a source, not left as a phrase that needs interpreting.
2. **Who reports it.** The sources are named, in order of precedence, with what happens when they disagree or revise.
3. **When it is read.** The moment of observation and the latest time a result may be awaited.
4. **What each situation pays.** Every situation the template lists maps to exactly one payout, including a fractional one.
5. **What happens off the expected path.** Postponed, suspended, abandoned, cancelled, moved, source unavailable.
6. **Where a person decides.** Any point the rule cannot settle in advance is named as a decision, with who decides and by when.
7. **Who can influence the outcome.** People who know or control the result ahead of time are identified, and the template says whether a contract on it should exist at all.

The first five can be written as structured data and checked by machine: every listed situation has exactly one result, and markets built on the same event do not contradict each other. The last two cannot be closed by a proof. No rule lists every situation the world can produce. What the design can promise is narrower and still useful: for a given template, every listed situation has exactly one result, and the places that still depend on a person are named and counted.

## The four problems specific to this kind of venue

Each of the three inputs turns into a concrete engineering problem. The outcome gives the first, the market the second, and the price the last two.

### 1. Settlement is its own system, and it is not always 0 or 1

In my measurement, 1.10% of 1,703,183 traded Kalshi sports markets settled at a value other than 0 or 1 (through 13 September 2026). Median time from close to settlement in election markets ran from about 0.3 minutes to about 60 minutes depending on the series, and two economics series had a 99th percentile of 48 days.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closed: trading ends
    Closed --> Proposed: outcome intake proposes a value
    Proposed --> UnderReview: review window opens
    UnderReview --> Proposed: value corrected before finality
    UnderReview --> Final: window ends, approver confirms
    Final --> Paid: payouts recorded
    Paid --> UnderReview: correction opened within the stated limit
    Paid --> [*]
```

- A payout value is an integer over a fixed denominator. No floating point.
- The person or process that proposes a value is not the one that approves it.
- The review window has a clock. When it runs out the market must either be final or be explicitly extended, with a recorded reason.
- Every settlement is a versioned record: market, settlement version, value, rule version, outcome report.
- Settling a large event is two steps: one settlement record makes the result official, then payouts are posted in batches. Correctness comes before speed here. No payout may be missed or made twice.
- A combo records which settlement version of each leg it used. If a leg is corrected, every combo that used the earlier version is recomputed and the difference is posted.
- Where the rule leaves the value to the venue's discretion, that is modelled as an explicit decision step with a named role and a time limit, not hidden inside "settlement".

### 2. Millions of short-lived markets

In my measurement of Kalshi's public data, 4,880,390 markets in 289,618 events settled between 13 September and 7 November 2026. A design that keeps a permanent book per instrument does not fit that.

- A market is a small record that points to a template and a rule version.
- Its identifier is derived deterministically from the template and the parameters, so asking twice for the same market returns the same market.
- An order book is created in memory on the first order and released when the market closes or empties.
- Settled markets move out of the operational store into an archive.
- Because one template produces a very large number of markets, a template is reviewed and tested as a unit. A mistake in a template repeats in every market made from it.

### 3. Combos trade by request for quote

A combo pays the product of its legs. Resting orders on arbitrary sets of outcomes do not scale; a small open-source engine notes that booking orders on arbitrary subsets of outcomes is at least as hard as exact cover.

- The combo identifier is a hash of its sorted legs, so creation is idempotent.
- Makers receive the request and quote inside a short window. A maker may have a final confirmation step, with a limit on how often it can decline.
- Fills go to the same ledger as order-book trades.
- Exposure is tracked per leg and per event, across all combos that share them.

Polymarket documents this shape for its own combos: a quote window of 400 ms, a last-look step for established makers, and a pause for makers who reject too large a share of selected quotes.

### 4. Resting orders need protection when the event moves

A goal moves the fair price by tens of cents within a second. A resting order that is not cancelled in time is filled at the old price by whoever learned of the event first.

- A delay on orders that would match immediately is a per-market, per-phase parameter (before the event, during it).
- Cancels travel on a priority path and never queue behind new orders.
- Makers can cancel a whole group of orders in one call, and all their orders are cancelled if their connection drops.
- Books can be cleared automatically when the event starts.

Polymarket documents a delay on marketable orders in sports markets and the automatic cancellation of resting orders at game start. The length of the delay is a product decision: longer lets makers quote tighter, shorter feels faster to takers.

## When something is wrong

The first four objectives are tested when a result, a payment or a rule turns out to be wrong. Three cases are handled explicitly.

- **Objections.** During the review window a participant can object to a proposed value, with evidence. The objection is a record. It is decided by a role other than the one that proposed the value, and the decision is published with its reason. Who sits in that role, and whether an objector posts a bond, is a governance choice outside this document. The architecture only requires that the roles are separate and that every step is recorded.
- **Corrections after payment.** A template states whether a result can be corrected after payout and for how long. A correction is a new settlement version. The difference is posted, and every market that depended on the old value is recomputed.
- **Rule changes.** A market keeps the rule version it was created under. A new version applies to new markets. Moving an open market to a new version is an explicit migration, recorded with its date and reason. The rule text of a settled market is never altered.

## Modules

Nine modules answer those four problems. Everything passes through one ordered log, and the audit module only reads. Matching is deterministic, so replaying the log after a failure rebuilds the same state.

```mermaid
flowchart TD
    GW[Gateway and sequencer]
    CR[Contract registry]
    MF[Market factory]
    OB[Order book engine]
    RFQ[RFQ service]
    LG[Ledger and collateral]
    OI[Outcome intake]
    ST[Settlement engine]
    AU[Audit and surveillance, read-only]

    GW --> MF
    GW --> OB
    GW --> RFQ
    CR --> MF
    MF --> OB
    MF --> RFQ
    OB --> LG
    RFQ --> LG
    OI --> ST
    CR --> ST
    ST --> LG
    LG --> AU
    ST --> AU
    GW --> AU
```

| Module | Responsibility |
|---|---|
| Gateway and sequencer | Authenticates, removes duplicate requests, and gives every command a place in one ordered log. |
| Contract registry | Holds templates, rule versions, the named outcome sources for each template, and the link from every market to the rule version it was created under. |
| Market factory | Creates a market from a template plus parameters, creates combos from sets of legs, and retires markets when they are done. |
| Order book engine | Matches single markets. Books exist in memory only while a market has orders. |
| RFQ service | Handles combos and large or custom contracts: a request goes to makers, quotes come back inside a short window, one is selected. |
| Ledger and collateral | Positions, netting, collateral held against open contracts, and payouts. Double-entry. |
| Outcome intake | Reads results from the named sources, reconciles more than one source, and produces a proposed outcome. |
| Settlement engine | Runs the settlement state machine, computes payouts including fractional ones, and recomputes dependent markets when a result is corrected. |
| Audit and surveillance | Reads the log and the ledger, checks the invariants listed below, and watches for trading by people who know or control an outcome. |

## Integration points

| Party | What it needs from the venue | Where it connects |
|---|---|---|
| Brokers and front ends | Order entry, positions and market data for their own customers | Gateway |
| Market makers | Quoting on the book and on request, group cancel, and the protection settings of each market | Order book engine, RFQ service |
| Outcome sources | To be named, per template, as the source of a result, with revisions kept as versions | Outcome intake |
| Intermediaries who structure custom contracts | A way to propose contract terms against existing templates, and block trades | Contract registry, market factory |
| Auditors, risk teams and regulators | Read access to trades, settlements and rule versions | Audit and surveillance |

## Invariants an outside party can check

These are the statements the design exists to keep true. Each can be checked from records the venue publishes: trades, settlement records with their versions, and rule versions with their history. The mechanisms in the section that follows are how the design keeps them.

1. The two sides of a binary contract pay a total of exactly one unit, including when the value is fractional.
2. Every change to a balance has exactly one authorised cause: a trade, a payout, a deposit, a withdrawal, a fee or a recorded correction.
3. Every payout points to one settlement version. Every settlement version points to one rule version and one outcome report.
4. Collateral held equals the maximum payout of the contracts that are open.
5. Open interest changes only in the three ways matching allows: a new pair is created, a position changes hands, or a pair is closed.
6. A combo's value equals the product of its legs at the settlement versions it recorded, and every combo that used the same leg version used the same value.
7. No trade is accepted on a market after it is final.
8. The time from a proposed value to a final one is inside the window the template states, or an extension is recorded.
9. The time from the end of trading to a proposed value is inside the latest time the template states, or the template's fallback has been applied.
10. For each template, every listed situation maps to exactly one payout, and markets on the same event do not contradict each other.
11. A market's rule version does not change after its first trade unless a migration is recorded, and never after it has settled.

## Idempotency

Idempotency is one of the mechanisms behind the invariants above: a retry must never create a second effect. Three layers are used together: duplicate removal at the gateway, exactly-once effect when a module consumes the log (it stores its position in the same transaction as its change), and a uniqueness rule in the ledger on the thing that must not repeat.

| Operation | What makes it unique |
|---|---|
| Create market | Template, rule version and canonical parameters |
| Create combo | Hash of the sorted legs |
| Place order | Account and client order identifier |
| Cancel order | Order identifier. Cancelling twice returns the same answer. |
| Amend order | Order identifier and order version |
| Post a trade to the ledger | Trade identifier and side |
| Record an outcome report | Market, source and the source's revision |
| Settle | Market and settlement version |
| Pay out | Market, settlement version and account |
| Deposit or withdraw | The external reference of the payment or transaction |

Settling again is not running settlement again. It creates a new settlement version and posts the difference.

A message log can also remove duplicate writes. That protects the log, not the effect of whoever reads it, so the uniqueness rule in the ledger stays as the last line of defence.

## Variant: when settlement runs on a public chain

The design above needs no blockchain. The venue keeps the ledger and settles on it, which is how a regulated exchange such as Kalshi works. This section covers the other case: users hold their own funds and payouts are released by a smart contract, so the ledger and settlement layers move into contracts.

- The contract accepts a result once. There is no second settlement version, so every correction must happen before the result is written. The review window becomes a time lock.
- Whoever holds the key that writes results controls where the money goes, even though the venue never holds funds. That key needs the strongest controls in the system.
- "Non-custodial" holds only if the contracts cannot be upgraded at will and a user can redeem without the venue's help.

## What this document does not cover

- Regulatory structure, licences and surveillance obligations.
- Security controls: authentication, key management and access.
- Margin for event contracts. The design assumes full collateral.
- Events with many mutually exclusive outcomes, and the release of collateral across them.
- Governance: who decides an objection, and under what rules.
- Pricing models for makers.
- Detailed data models, interfaces and disaster recovery.

## Measurements referenced

All figures are my own measurements from the public APIs of the venues. They have not been independently verified.

- Kalshi, 13 September to 7 November 2026: 4,880,390 markets in 289,618 events settled.
- Kalshi sports, through 13 September 2026: 18,722 of 1,703,183 traded markets (1.10%) settled at a value other than 0 or 1; they made up 0.24% of volume.
- Kalshi elections, 3 to 7 November 2026: median close-to-settle time about 0.3 minutes, about 30 minutes or about 60 minutes depending on the series.
- Kalshi, data to 13 September 2026: two economics series (KXU3 and KXPAYROLLS) had a 99th-percentile close-to-settle time of 1,154 hours, about 48 days.

## Sources

Read between 29 November and 9 December 2026.

- Kalshi API documentation, order book responses and market settlement: https://docs.kalshi.com/getting_started/orderbook_responses.md and https://docs.kalshi.com/getting_started/market_settlement.md
- Kalshi API documentation, RFQs and combos: https://docs.kalshi.com/getting_started/rfqs
- Polymarket documentation, prices and order book: https://docs.polymarket.com/concepts/prices-orderbook
- Polymarket documentation, order lifecycle and taker delay: https://docs.polymarket.com/concepts/order-lifecycle
- Polymarket documentation, resolution: https://docs.polymarket.com/concepts/resolution
- Polymarket documentation, combos for market makers: https://docs.polymarket.com/trading/combos/market-makers
- Polymarket help centre, limit orders in sports markets: https://intercom.help/polymarket/en/articles/13364444-limit-orders
- Polymarket CTF Exchange V2, match types: https://github.com/Polymarket/ctf-exchange-v2

## Licence

Text and diagrams: Creative Commons Attribution 4.0 International (CC BY 4.0).
