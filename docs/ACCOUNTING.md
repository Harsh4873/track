# Ledger reference

What the Track API enforces. The code is `functions/src/domain.ts` (accounting and validation), `functions/src/service.ts` (routing and authentication) and `shared/types.ts` (inputs and returned state).

## Endpoints

| Endpoint | Caller | Purpose |
|---|---|---|
| `POST /v1/session` | Browser | Trade the access code for a read-only session |
| `DELETE /v1/session` | Browser | Lock: delete the session |
| `GET /v1/state` | Browser or updater | Ledgers, recent tickets, cards |
| `POST /v1/bootstrap` | Updater | Create the ledger once, with opening balances, goals and policies |
| `POST /v1/events` | Updater | Append one accounting event |
| `POST /v1/cards` | Updater | Publish the day's cards |

## Amounts

Amounts are whole cents. A ticket's return includes its stake. Each ledger keeps available `A`, outstanding `O`, realized profit `P` and a budget per Central day.

- Placing: `A -= stake + fee`, `O += stake`. Needs `A >= stake + fee` and the ledger's minimum stake.
- Settling: `A += return - settlement fee`, `O -= stake`, `P += (return - settlement fee) - stake - placement fee`. A loss returns 0.
- Exchange tickets are built from fills. The stake must equal the sum of quantity times price, rounded to a cent.
- Goal progress is available balance over the goal, from 0 to 100%. Playthrough credit counts the stakes of tickets that were not voided.
- American odds from decimal `d`: `+100(d - 1)` when `d >= 2`, otherwise `-100 / (d - 1)`. Implied percent is `100 / d`.

## Events

| Event | Effect |
|---|---|
| `place` | Records a confirmed slip. Needs an explicit placement confirmation. |
| `fill` | Adds exchange fills to an open ticket. |
| `result` | Marks a ticket Pending with a note. No money moves. |
| `settle` | Closes a ticket as won, lost, void or cashed out. Needs an explicit confirmation that the app settled it. |
| `adjust` | Deposit, withdrawal, or a correction that points at an earlier event. |
| `balance_report` | Records a reported balance. It names the balance it expects to replace, so an old report is refused. |
| `correct_settlement` | Settles a closed ticket again. Only the difference moves. |
| `correct_place` | Replaces open tickets, refunding their cost, or records corrected ones. |
| `open_book`, `update_policy`, `retire_book` | Ledger lifecycle. A ledger can only retire with no open tickets. |

Mistakes are fixed with a correction event that points at the original, never by rewriting it. No event may take a balance below zero, be dated in the future, or be dated before the ledger began.

## Limits on proposed stakes

When the Central day changes, the day's bankroll `B` is fixed at the available balance and spend `S` starts at zero. A proposed cost `c` (stake plus fees) must satisfy all of:

- `c <= max(0, min(A - reserve floor, floor(B * max share) - S, daily cap - S))`
- `c <= floor(B * share for the card's tier) - S`
- `c >= ceil(B * minimum share)`

The floor, share and cap are optional and set per ledger. They apply to proposals. A confirmed slip records what was really staked and only has to be covered by the balance and meet the minimum stake. A placement recorded late for an earlier day counts against that day, and only if that day already has a budget.

## What a proposed card needs

- A tier, at least one source and at least one condition that would cancel it.
- The app's own price, settlement rules, essential lineups, combined price and correlation all checked. A price from another site is not enough.
- Every market still ahead, and every quote younger than the ledger's maximum quote age.
- Pick count and price inside the ledger's policy, including per-leg limits where set.
- No event that already has open money on another ledger or another card in the same batch.
- A ledger that is not halted and is under its open-ticket limit.
- Matching arithmetic: `return = round(stake * d)`, `profit = return - stake - fees`.

Cards that are not proposals carry a zero stake and no return or profit.

## Repeated requests and storage

Every write carries an idempotency key. The same key with the same body returns the current state without applying twice; with a different body it is refused. The ledger document keeps up to 50 recent tickets per ledger and drops the oldest settled ones first. Every version of every ticket also has its own record, so nothing is lost.
