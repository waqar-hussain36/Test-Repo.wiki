# Backend review of the web team's requests (BE_REQUESTS.md)

Reviewed on 2026-10-30 against `develop` at `2a826e7` (PR #463). This covers the 23 requests marked
"BE pending". It comes from reading the code. No code was changed and no tests were run. Requests
marked "Done both sides" were not re-checked.

Each request was tested with three questions:

1. Is the problem real in today's code?
2. Can FE already get this from an existing API?
3. Is the backend the right place for it, and is the cost and risk worth it?

## Summary

| Decision | Count | Requests |
|---|---|---|
| Already done | 4 | BE-28, BE-30, BE-31, BE-33 |
| Not needed, an existing API already gives it | 3 | BE-35, BE-36, BE-42 |
| Reply only, no code | 1 | BE-39 |
| Not now | 2 | BE-37, BE-46 |
| Do | 13 | BE-21, 22, 23, 24, 25, 27, 29, 32, 34, 38 (part), 40 (part), 41, 43 |

Two of the 13 are only partly accepted:

- **BE-38:** the totals are accepted. Changing the badge ranking is refused.
- **BE-40:** `billsCount` is accepted. Undoing a whole bill is deferred.

## 1. Already done (PR #463)

The FE document is out of date on these. It was checked at PR #462, and PR #463 was merged later the
same day. FE must use the real names below.

| # | FE asked for | What the code has |
|---|---|---|
| BE-28 | `workers[]` with each worker's payment | `onlineWorkerIds[]`; anyone not listed counts as cash. Returns `totalToPay` and `cashNeeded`. |
| BE-30 | `totalTips` | `totalTips` |
| BE-31 | Nested `lines.cashIn`, `lines.cashOut`, etc. | Flat `lines[]`, plus `onlineInByChannel` |
| BE-33 | `givenCount`, `returnedFromPayouts` | `givenCount`, `takenFromPay` |

Before telling FE, confirm that PR #463 is live on staging. Staging deploys are manual.

## 2. Not needed: an existing API already gives it

### BE-35: `placement: "top"` when creating a service

FE can already do this with two calls:

1. `POST shop/:shopId/services`
2. `PUT shop/:shopId/services/order`, with the new id first

Why this is enough:

- Both routes need the same permission (Services).
- If the second call fails, the service simply stays at the end of the list. No money is affected,
  and the owner can drag it.
- A wrong list is refused (`ServiceOrderIncomplete`).
- The audit log shows a create and a reorder, which is what happened.

### BE-36: service counts ("23 services · 21 active")

`GET shop/:shopId/services` has no paging, and it returns every service when `isActive` is not sent.
Each row has `active` and `isSystem`, so FE has all it needs to count them.

The FE rule "the web does not count rows" exists for paged lists and for money. Neither applies here.
Counting a complete list of about 23 rows cannot go wrong, and FE itself marked this "design only".

### BE-42: `lastPayout` on worker detail

`GET shop/:shopId/payouts?workerId=<id>&pageSize=1` already returns this payout:

- It is ordered by `period_end` descending, the same order worker detail uses.
- It hides voided rows.
- It includes the amount and how it was paid.

FE only considered the money record pages and missed this API. It needs one extra call, for a tile
FE marked low priority.

FE should note two things:

- `amountPaid` can be 0 when a worker hands tip money back. The worker dashboard had a "Paid Rs 0" bug
  from this.
- This route needs the Paying workers permission, so a manager without it gets no tile. That is
  correct.

## 3. Reply only, no code

### BE-39: the busy-days sentence and bars disagree

This is not a bug. The two measure different things:

- **Bars:** average services per working day for that weekday.
- **Sentence:** that weekday's share of all services in the period.

A weekday the shop opened on less often can have the tallest bar and still not be in the sentence.
The API already sends `insight.weekdays`, so FE can mark those days on the chart. Changing the
calculation would also change the phone app's text, with no error to fix.

## 4. Not now

### BE-37: a service with "Any price"

PR #461 just made a price of at least Rs 1 mandatory, because Rs 0 was silently creating free
services. This request goes the opposite way. It also changes the bill flow, the "below shop rate"
report and the phone app. Product must decide first, and FE agrees.

### BE-46: change "keep me signed in" after login

The problem is real, but the need is small:

- The user already makes this choice on Sign In, and can log out and in again to change it.
- FE has not built the switch.
- It would add a new write route to the sign-in system, on an app that holds money records.

The value does not justify that today. If product asks for it, it is a small job: save `rememberMe`
on the session, then run the normal refresh.

### BE-40, first part: undo a whole bill

The gap is real, but nothing is wrong today:

- FE hides the Undo button, and entries can still be deleted one at a time.
- The tip goes with its line, because bill tips are linked to each worker's first line.

Doing it properly is the riskiest job in this list:

- `voidLog` must be refactored to share a transaction. Offline sync depends on it.
- Workers must be locked in a fixed order.
- Manager rules must be decided: an undo button needs a reason, and only today's entries can be
  deleted.
- It must also close waiting change requests and reopen bookings (`reopenIfBillGone`).

This should not be done for a low-priority button before go-live.

## 5. What we need to do

### Bugs

**BE-21: an invite accepted on its start day is called "late"**

- **Real?** Yes. `join-request.service.ts` compares timestamps, so the owner gets a false message
  whenever the worker accepts later on the start day.
- **Correction to FE:** the claim that earlier work that day "can't be added" is no longer true.
  `isBeforeWorkerStart` now compares days. The false message remains, along with a start time and pay
  period that begin later than the day the owner chose.
- **Fix:** compare shop calendar days, and keep the proposed date when it is today or later.
- **Risk:** the rehire check refuses a start before `leftAt`. A worker who left today and is re-invited
  for today must keep using the accept time.

**BE-29: "1 workers paid."**

- **Real?** Yes. It is a grammar error, in Roman Urdu and Urdu as well.
- **Fix:** add a singular message in all three languages.

### Only the backend can provide these

**BE-41: commission and filters on `service/logs`**

- **Commission:** FE can't calculate it, because `calcTotalCommissions` has its own rules (the
  material cost goes into it). The helper `commissionView` already exists.
- **Filters:** the list is paged, so FE can't filter it.
- **Security:** `withoutEarnings` already removes `commission`, so add the field before that step.
- **Path:** the real path is `service/logs`, not `service-logs`.

**BE-38, second part: totals for the workers table**

- **Why:** the rows are paged, and BE's own rule says FE never sums them.
- **Fix:** add `totalSales`, `hisEarnings`, `leftForShop` and `overrideRate`. The list and the totals
  use the same workers, so they will match.

**BE-38, first part: re-rank the badge. Refused.**

- **Why refused:** the phone app reads this badge's `contribution`. Ranking by `leftForShop` would make
  it show a figure that is not the top contribution.
- **What FE should do instead:** call
  `GET report/worker/earnings/list?sortBy=shopShare&pageSize=1`. That sort already orders by
  `leftForShop`, and the top row has the worker and the amount. FE shows the tile only if the amount
  is above 0.

**BE-24: `workerId` on `report/sales/discounts`**

- **Why:** the list is paged, and no other API lists one worker's discounts. `service/logs` has no
  discount filter.
- **Fix:** filter only the entries.
- **Addition FE missed:** this response has no `hasMore`, so add one or the filtered list can't page
  correctly. No new query is needed, because `byWorker` already has the worker's count.

**BE-32: `paidDaysOff { used, allowed }` on `GET attendance/day`**

- **Why:** no API gives `allowed` for all workers together. The Month Register doesn't send it, and
  the other route is per worker.
- **Fix:** the roster already calculates it. Send only those two numbers, not the money fields beside
  them.
- **Limit to tell FE:** `used` counts up to the selected day. A past date can be lower than the Month
  Register.

**BE-34: `workers` and `stillToPayWorkers` on bonuses**

- **Why:** the list is paged, so FE can't count different workers.
- **Fix:** two distinct counts on the existing queries.

**BE-40, second part: `billsCount` on Day End**

- **Why:** FE can't count bills from what it has.
- **Fix:** count distinct `bill_id`, and count an entry with no bill as one bill.
- **Priority:** low. Today's label ("9 services · Rs 42,950") is still correct.

### Small and low risk

**BE-27: `moneyInByWeek` on the dashboard**

FE could group `moneyInByDay` itself, since that list is complete. It is still accepted because money
totals belong on the backend, and this keeps the weeks equal to `thisMonth.in`. It needs no new query,
only grouping the existing days into 7-day chunks, the same weeks P&L uses.

**BE-43: `phone` on the workers list**

The list is limited to the owner and managers with Team, the same people who can already see the phone
on worker detail, so it exposes nothing new. The code comment "no phone per FE request" must be
updated. The optional `search` is not needed.

**BE-22: "Online account None → JazzCash"**

Accepted with a smaller fix than FE suggested. Merging the payment and account rows would change the
stored rows, the translated text and the phone app's card. Instead, show "No account" for an empty
online account. FE already listed this as an alternative. Old saved English rows keep their text.

**BE-25: device names in the app's language**

The project rule is that every message a person can read is translated, and this one breaks it. The
`@RequestLanguage()` decorator already exists.

**BE-23: export file names**

A one-line change for `worker-statement` and `work-entries`, plus one test and one Swagger mock.
Refused: adding the worker's name to the file name, because it needs an extra lookup and adds nothing.

## 6. Build order

1. BE-21, BE-29
2. BE-41, BE-38 (totals), BE-24, BE-32
3. BE-34, BE-27, BE-43, BE-40 (`billsCount`)
4. BE-22, BE-25, BE-23

## 7. Messages for the other teams

**FE team**

- Use the real names for BE-28, BE-31 and BE-33.
- BE-35: call create, then reorder.
- BE-36: count the rows.
- BE-42: use the payouts list.
- BE-38 tile: use the sorted list.
- BE-39: use `insight.weekdays`.
- BE-32: `used` counts up to the selected day.
- BE-46 and BE-40 Undo: not now.

**Product team**

- Decide on BE-37.
- Say if BE-46 or BE-40 Undo are needed before go-live.
