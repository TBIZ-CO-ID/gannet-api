# Gannet API Documentation

Welcome to the official documentation for the Gannet API - a simple solution for booking flight, hotel, train, and more.

## 📚 Overview

Gannet API implements the [JSON-RPC 2.0](https://www.jsonrpc.org/) specification, providing a robust and standardized way to handle travel-related operations. The API supports:

- 🛫 Flight bookings, scheduling, and management
- 🏨 Hotel search, booking, and reservation management
- 🚆 Train search, booking, and ticketing (KAI)
- 🔐 Secure authentication and token management

## 🚀 Quick Start

### Interactive API Explorer

Try out the API methods directly in your browser using our [Interactive API Playground](https://playground.open-rpc.org/?schemaUrl=https://raw.githubusercontent.com/TBIZ-CO-ID/gannet-api/refs/heads/main/pub/openrpc.json).

### Development Tools

This repository includes ready-to-use [Bruno](https://www.usebruno.com/) collections in the [./pub/bruno](./pub/bruno) directory. Bruno provides a lightweight, fast, and modern alternative to Postman for API testing and exploration.

## 📖 API Methods Reference

### 🔑 Authentication

| Method         | Description                   | Example                                            |
| -------------- | ----------------------------- | -------------------------------------------------- |
| `token:create` | Generate authentication token | [View Example](./pub/example/00_create_token.json) |

### ✈️ Flight Operations

| Method                 | Description                | Example                                                                                             |
| ---------------------- | -------------------------- | --------------------------------------------------------------------------------------------------- |
| `flight:schedule:list` | List available flights     | [View Example](./pub/example/01_flight_schedule_list.json)                                          |
| `flight:schedule:fare` | Get flight pricing         | [View Example](./pub/example/02_flight_schedule_fare.json)                                          |
| `flight:fare:rules`    | Get fare rules (ATPCO)     | [View Example](./pub/example/06_flight_fare_rules.json)                                             |
| `flight:book`          | Create flight booking      | [View Example](./pub/example/03_flight_book.json)                                                   |
| `flight:sync`          | Synchronize booking status | [View Example](./pub/example/04_flight_sync.json)                                                   |
| `flight:cancel`        | Cancel flight booking      | [View Example](./pub/example/05_flight_cancel.json)                                                 |
| `flight:issue`         | Issue flight tickets       | [Success](./pub/example/05_flight_issue_success.json) · [Error](./pub/example/05_flight_issue.json) |

### 🏨 Hotel Operations

| Method                       | Description             | Example                                                          |
| ---------------------------- | ----------------------- | ---------------------------------------------------------------- |
| `hotel:destinations:list`    | Search destinations     | [View Example](./pub/example/11_hotel_destinations_list.json)    |
| `hotel:searchby:destination` | Find hotels by location | [View Example](./pub/example/12_hotel_searchby_destination.json) |
| `hotel:fetch:detail`         | Get hotel details       | [View Example](./pub/example/13_hotel_fetch_detail.json)         |
| `hotel:fetch:booking`        | Get booking details     | [View Example](./pub/example/14_hotel_fetch_booking.json)        |
| `hotel:fetch:rooms`          | Get available rooms     | [View Example](./pub/example/15_hotel_fetch_rooms.json)          |
| `hotel:room:checkprice`      | Verify room pricing     | [View Example](./pub/example/16_hotel_room_checkprice.json)      |
| `hotel:book`                 | Create hotel booking    | [View Example](./pub/example/17_hotel_book.json)                 |
| `hotel:cancel`               | Cancel hotel booking    | [View Example](./pub/example/18_hotel_cancel.json)               |
| `hotel:issue`                | Issue hotel voucher     | [View Example](./pub/example/19_hotel_issue.json)                |

### 🚆 Train Operations

KAI trains. This product is being rolled out and is enabled per account; until then these methods answer `TRAIN-NOT-ENABLED`. An enabled account must also be approved for trains: until then searching, booking and issuing answer `TRAIN_CLIENT_NOT_APPROVED`, see [Train Errors](#train-errors).

| Method                | Description           | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `train:stations:list` | List train stations   | [View Example](./pub/example/21_train_stations_list.json)                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `train:schedule:list` | List available trains | [View Example](./pub/example/22_train_schedule_list.json)                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `train:book`          | Hold seats on a train | [Success](./pub/example/23_train_book.json) · [Error](./pub/example/23_train_book_error.json) · [Not saved](./pub/example/23_train_book_not_saved.json) · [Not approved](./pub/example/23_train_book_not_approved.json)                                                                                                                                                                                                                                                    |
| `train:fetch:booking` | Get booking details   | [Issued](./pub/example/24_train_fetch_booking.json) · [Issue checked by our staff](./pub/example/24_train_fetch_booking_manual.json) · [Issue confirmed by our staff](./pub/example/24_train_fetch_booking_issued_by_staff.json) · [Issue rejected](./pub/example/24_train_fetch_booking_rejected.json) · [Issued, answered from our record](./pub/example/24_train_fetch_booking_from_record.json) · [Read failed](./pub/example/24_train_fetch_booking_read_failed.json) |
| `train:seatmap`       | Get the seat map      | [View Example](./pub/example/25_train_seatmap.json)                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `train:seat:change`   | Change seats          | [View Example](./pub/example/26_train_seat_change.json)                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `train:cancel`        | Cancel a hold         | [Cancelled](./pub/example/27_train_cancel.json) · [Refused, issue not known yet](./pub/example/27_train_cancel_refused.json) · [Refused, already issued](./pub/example/27_train_cancel_already_issued.json)                                                                                                                                                                                                                                                                |
| `train:issue`         | Issue the ticket      | [Issued](./pub/example/28_train_issue_success.json) · [Not known yet](./pub/example/28_train_issue_unknown.json) · [Rejected](./pub/example/28_train_issue_rejected.json) · [Refused, cancel under way](./pub/example/28_train_issue_cancel_in_progress.json) · [Not sent](./pub/example/28_train_issue_not_sent.json) · [Issued, confirmed by our staff](./pub/example/28_train_issue_issued_by_staff.json)                                                               |

## 🔄 Workflow Guides

### Flight Booking Workflow

1. **Search Phase**
   - Search flight schedules using `flight:schedule:list`
   - Optionally read the fare rules (penalties, changes, refunds) with `flight:fare:rules`, for fares that carry a `fareRuleKey`
   - Verify pricing with `flight:schedule:fare`

2. **Booking Phase**
   - Create booking using `flight:book`
   - Monitor booking status with `flight:sync`

3. **Completion Phase**
   Either:
   - Issue tickets using `flight:issue`
   - Or cancel booking using `flight:cancel`

[View Complete Flight Booking Example](./pub/example/FLIGHT_EXAMPLE_1.jsonc)

### Hotel Booking Workflow

1. **Search Phase**
   - Find destinations using `hotel:destinations:list`
   - Search hotels using `hotel:searchby:destination`
   - Get detailed information with `hotel:fetch:detail`
   - Check room availability using `hotel:fetch:rooms`

2. **Room Selection**
   Understanding `roomCombinationType` (passed through unchanged from the hotel supplier, so treat it as an open string — see [`RoomCombinationType`](#roomcombinationtype-string)):
   - `FixedRoomCombination`: Must select specific room combinations (the value seen in the examples)
   - `FreeRoomCombination`: Flexible room selection
   - `IdenticalRoomCombination`: All rooms must be same type
   - `FlexibleRoomCombination`: Listed in an earlier version of the OpenRPC schema

   Send one `roomIDS` entry per room, each with its own `roomNumber`; the same `roomID` may be repeated for several rooms of the same type.

3. **Price Verification**
   - Verify current room pricing using `hotel:room:checkprice`
   - This ensures prices haven't changed before booking

4. **Booking Phase**
   - Create booking using `hotel:book`
   - Monitor status with `hotel:fetch:booking`

5. **Completion Phase**
   Either:
   - Issue voucher using `hotel:issue`
   - Or cancel booking using `hotel:cancel`

[View Complete Hotel Booking Example](./pub/example/HOTEL_EXAMPLE_1.jsonc)

### Train Booking Workflow

1. **Search Phase**
   - Get the stations using `train:stations:list` (the list rarely changes, cache it)
   - Search trains using `train:schedule:list`: one day, one way

2. **Booking Phase**
   - Hold seats using `train:book`, with a new `clientReference` for every attempt
   - The amount to charge is `price.TOPSellingFare` of this response. For an account that pays from its deposit, `train:issue` debits this same amount: the NET price plus the `markupPercent` and `platformFee` of your `profileTrain`. Fares in `train:schedule:list` do not include the KAI service fee yet
   - Optionally choose seats using `train:seatmap` and `train:seat:change`

3. **Completion Phase**
   Either:
   - Issue the ticket using `train:issue`, at least 3 minutes before `holdUntil`. Later it is refused with `TRAIN-HOLD-TOO-SHORT`, so stop taking your customer's payment some minutes before that
   - Or cancel the hold using `train:cancel`. This is refused while an issue of the booking is under way or not known yet, and once the ticket is issued; `train:issue` is refused while a cancel of the booking is under way

#### The three results of `train:issue`

`result.status` "OK" alone does not mean that the ticket was issued.

| Result               | `result.status` | Response                                                                                                                              | What to do                                                                                                          |
| -------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Issued               | `OK`            | `trainIssueResponse.orderStatus` is "issued"                                                                                          | Done                                                                                                                |
| Not known yet        | `OK`            | `trainIssueResponse.orderStatus` is "booked" and `issueOutcome` is "unknown"; the reason is in `trainError`, with `outcome` "unknown" | Do not refund and do not cancel. Read `train:fetch:booking` until `issue.status` is `issued` or `rejected`          |
| Certainly not issued | `ERROR`         | `trainError.outcome` is "rejected"                                                                                                    | Fix the cause and issue again while the hold lasts. Or call `train:cancel` and then refund your customer, see below |

Tell the three apart by these fields, not by `errorCode`. An error of the supplier that does not prove that no ticket was issued is "not known yet" as well (`trainError.httpStatus` is then set), and the deposit stays debited until the outcome is known.

A response takes at most about 100 seconds; after that it is "not known yet" and the server carries on. Follow it with `issue` in the `train:fetch:booking` response:

| `issue.status`  | Meaning                                                                                                                                                                                                                                                                                                                                                                                     | What to do                                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `issue` is null | No issue has reached the server                                                                                                                                                                                                                                                                                                                                                             | You may issue                                                                                                                                 |
| `pending`       | Not known yet. The server keeps reading the order, for about 6 hours after the issue started. It becomes `issued`; or `refunding` and then `rejected`, once the supplier reports that the issue failed, or after a few minutes when the ticket was never requested from the supplier. It becomes `manual` after those 6 hours, or at once when the order is read as "canceled" or "expired" | Read again later. Do not refund. `train:cancel` is refused                                                                                    |
| `issued`        | The ticket is issued. With `confirmedBy` "staff", our staff confirmed it after `manual`: they saw the booking paid, `issue.kaiBookingCode` is the KAI booking code they read, and `orderStatus` can stay "hold", "canceled" or "expired"                                                                                                                                                    | Done. Do not refund because of `orderStatus`. `train:cancel` is refused                                                                       |
| `refunding`     | Certainly not issued; the deposit is still being credited, which can take more than 30 minutes. It becomes `rejected`, or `manual` when the deposit could not be settled automatically                                                                                                                                                                                                      | Read again later. It cannot be issued again yet                                                                                               |
| `rejected`      | The last issue certainly failed and the deposit is complete; `errorCode` tells why                                                                                                                                                                                                                                                                                                          | You may issue again while `orderStatus` is "hold"                                                                                             |
| `manual`        | Our staff is checking it by hand. There is no time limit, and the deposit is not credited before they have decided. It becomes `issued` or `rejected`                                                                                                                                                                                                                                       | Do not issue again or refund on your own. `train:cancel` is refused. Keep reading at a long interval, or contact support with the `bookingID` |

- Reading once a minute is enough at first, and less often later: the server settles an open issue by itself every few minutes. When `train:fetch:booking` itself fails or times out, that does not tell whether a ticket was issued, and it changes nothing: read again later. A failed read ([example](./pub/example/24_train_fetch_booking_read_failed.json)) has `result.status` "ERROR" and a `trainError`, and neither `trainDetailResponse` nor `issue`, whether `issue` would be null, `pending`, `refunding`, `rejected` or `manual`: so while the read fails you cannot see `manual` either. Only an issued ticket is still answered while the supplier cannot be read, see the next point. After a `train:issue`, if the read still fails one hour after `holdUntil`, stop polling and contact support with the `bookingID`. Do not refund your customer, and do not repeat `train:issue` to find out the status: after `rejected` it starts a new attempt, which can issue a ticket.
- An issued ticket stays readable while the supplier cannot be read. When the supplier answers with an error, does not answer in time, or answers without a complete order, and `issue.status` is `issued`, `train:fetch:booking` answers "OK" from the server's own record ([example](./pub/example/24_train_fetch_booking_from_record.json)). Recognise it by `answeredFrom` "record" in `trainDetailResponse`, which is present only in this answer. The booking is what a repeated `train:issue` answers: `orderStatus` "issued", and the journey, passengers, seats and price as the server stored them, not read from the supplier now; `issue` is the same as on any other read. `paxes` have no `identityNumber`. If the server cannot read its own record at that moment either, the read fails as in the point before. For a ticket that our staff confirmed while the supplier could not be read, `supplierCode`, `bookingCode`, `journey` and `paxes` are absent, and `price` has no `currency`, `basicFare` and `additionalFee`. When the supplier can be read again, the answer is the supplier's again and has no `answeredFrom`; for a ticket that our staff confirmed, `orderStatus` can then read "hold", "canceled" or "expired" again, so go by `issue.status`.
- **With `pending` or `manual`, `orderStatus` proves nothing.** "hold", "canceled" or "expired" does not mean that no ticket was issued: the payment can have reached KAI although the order does not show it. Do not refund your customer because of `orderStatus`, the age of the booking, or a `holdUntil` that has passed. Wait for `issued` or `rejected`.
- With `issued` and `confirmedBy` "staff" ([example](./pub/example/24_train_fetch_booking_issued_by_staff.json)), `orderStatus` can stay "hold", "canceled" or "expired" for good: the order does not show the ticket, but the ticket exists and the deposit stays debited. `train:issue` for that booking answers "Issued" from what the server stored ([example](./pub/example/28_train_issue_issued_by_staff.json)): `orderStatus` "issued", the `kaiBookingCode` that our staff read, and the journey, passengers, seats and price of the hold. They were not read again from the supplier after the payment. When the supplier could not be read at the time our staff confirmed the ticket, `supplierCode`, `bookingCode`, `journey` and `paxes` are absent, and `price` has no `currency`, `basicFare` and `additionalFee`.
- The server never cancels a hold by itself. An issue that is not known yet is settled by the server only when the order becomes "issued", when the supplier reports that the issue failed, or when the ticket was never requested from the supplier after the debit: only in the last two cases is the deposit credited automatically, in the last one usually within a few minutes. Every other case goes to our staff (`manual`), who credit the deposit after they have seen that the booking was not paid, or confirm the ticket (`issued` with `confirmedBy` "staff") after they have seen it paid.
- While `issue.status` is `pending` or `manual`, `train:cancel` is refused and nothing is cancelled: `TRAIN-ISSUE-IN-PROGRESS` or `TRAIN-ISSUE-MANUAL`, with `outcome` "rejected" ([example](./pub/example/27_train_cancel_refused.json)). Such a hold has to stay, because the ticket can still appear on it. Once `issue.status` is `issued`, `train:cancel` is refused with `TRAIN-ALREADY-ISSUED`, `outcome` "rejected" ([example](./pub/example/27_train_cancel_already_issued.json)): nothing is cancelled, whatever `orderStatus` reads, also when the order of a ticket that our staff confirmed still reads "hold". An issued ticket cannot be cancelled with this API.
- The other way round, while a `train:cancel` of a booking is under way, `train:issue` for it is refused with `TRAIN-CANCEL-IN-PROGRESS`, `outcome` "rejected" ([example](./pub/example/28_train_issue_cancel_in_progress.json)): nothing is debited or sent, and `issue.status` is `rejected` with that `errorCode`. Read `train:fetch:booking`: when the cancel has ended and `orderStatus` is still "hold", you may issue again. If the refusal goes on after the cancel has answered, try again after about 3 minutes. A cancel and an issue that arrive at the same moment can both be refused (`TRAIN-ISSUE-IN-PROGRESS` and `TRAIN-CANCEL-IN-PROGRESS`) with nothing sent: repeat the one you want.
- Repeating `train:issue` for the same booking is safe: it never gives two tickets or two debits. While `issue.status` is `pending` or `manual` nothing is sent, and the answer is "not known yet" again (`TRAIN-ISSUE-IN-PROGRESS` or `TRAIN-ISSUE-MANUAL`). After `issued` nothing is sent either, and the answer is the ticket again. After `rejected` it is a new attempt, which can issue the ticket.
- Before you refund your customer, make sure that no `train:issue` can still succeed: while the hold lasts, a retry, or an earlier request whose response was lost, can still issue the ticket. So call `train:cancel` first:
  - The cancel answers `orderStatus` "canceled" or "expired": read `train:fetch:booking` once more. Refund when `issue` is null or `rejected`; otherwise follow the table above. A hold whose time has passed usually becomes "expired", not "canceled".
  - The cancel was refused with `TRAIN-ISSUE-IN-PROGRESS` or `TRAIN-ISSUE-MANUAL`: an issue is under way or not known yet. Do not refund, follow the table above. When `issue.status` then reads `rejected`, that issue is over: call `train:cancel` again.
  - The cancel was refused with `TRAIN-ALREADY-ISSUED`: the ticket is issued. Do not refund.
  - The cancel failed for another reason, or its outcome is `unknown`: read `train:fetch:booking`. With `issue.status` `issued`, `pending`, `refunding` or `manual`, follow the table above. With null or `rejected`, read again after `holdUntil`: if it still is null or `rejected`, and `orderStatus` is not "booked" or "issued", refund.
  - `issue` is null or `rejected`, but `orderStatus` is "booked" or "issued": a ticket may exist. Do not refund, contact support.
- A rejection without a `bookingID` is only about that request. The usual one is an expired token: a token is valid for 2 hours, after that every train method answers `EXPIRED-TOKEN` and does nothing. Create a new token with the same `profileTrain` and send the same request again.
- A refusal because the account is not approved for trains (`TRAIN_CLIENT_NOT_APPROVED`, `TRAIN_APPROVAL_UNAVAILABLE`) is "certainly not issued" too, and the debit of that attempt is credited back at once. It is only about that request: an earlier issue that is `pending` or `manual` stays as it is.
- "Certainly not issued" does not always mean that the deposit is back already. After `TRAIN-ISSUE-NOT-SENT` ([example](./pub/example/28_train_issue_not_sent.json)) the ticket was never requested from the supplier, and a debit that was already made is credited back automatically: `issue.status` is `pending` and then `refunding` for a few minutes, and `rejected` when the deposit is complete ([example](./pub/example/24_train_fetch_booking_rejected.json)). Read `issue.status` before you issue again: only after `rejected` does `train:issue` start a new attempt.

#### Train Errors

A failed request has `result.status` "ERROR" and a `trainError`. For methods that change something (`train:book`, `train:seat:change`, `train:cancel`, `train:issue`), `trainError.outcome` tells whether it happened:

| `outcome`  | Meaning                     | What to do                                                              |
| ---------- | --------------------------- | ----------------------------------------------------------------------- |
| `rejected` | It certainly did not happen | Fix the cause and try again; `train:book` needs a new `clientReference` |
| `unknown`  | It may have happened        | Read `train:fetch:booking` first. Do not repeat it blindly              |

The same `errorCode` can come with either outcome, depending on the method: `TRAIN-ISSUE-IN-PROGRESS` is `unknown` on `train:issue` and `rejected` on `train:cancel`. Methods that only read (`train:stations:list`, `train:schedule:list`, `train:fetch:booking`, `train:seatmap`) have no `outcome`.

Treat a timeout or a lost connection as `unknown` too. The connection can be closed after about 2 minutes, while a `train:book` can take longer; the server still finishes it and keeps the result. If `train:fetch:booking` then answers `TRAIN-BOOKING-NOT-FOUND`, the `train:book` has not reached the server: send it again with the **same** `clientReference`. That never makes a second hold, also when the first request still arrives.

`errorCode` is an open list. Codes that need special care:

| `errorCode`                        | Meaning                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TRAIN-DUPLICATE-CLIENT-REFERENCE` | This `clientReference` was used before. `bookingID` is that earlier booking: read it first                                                                                                                                                                                                                                                                                                            |
| `BOOKING-ALREADY-EXISTS`           | There already is a booking for the same train, date and passengers: on hold, being issued, or issued. Read your earlier booking first, by its own `clientReference`; `bookingID` here is the refused attempt. If you have none, it was made elsewhere: try again after its hold has ended, or contact support                                                                                         |
| `TRAIN-BOOKING-IN-PROGRESS`        | `train:fetch:booking` only: the hold may still be being made, for up to about 5 minutes. Read again later                                                                                                                                                                                                                                                                                             |
| `ORDER_NOT_FOUND`                  | `train:fetch:booking` after that time: no booking was recorded. The seats may stay blocked until the hold time has passed, at no cost                                                                                                                                                                                                                                                                 |
| `TRAIN-BOOKING-NOT-FOUND`          | This `bookingID` or `clientReference` is not known for this account                                                                                                                                                                                                                                                                                                                                   |
| `TRAIN-BOOKING-NOT-CONFIRMED`      | The result of the hold is not known yet: call `train:fetch:booking` first                                                                                                                                                                                                                                                                                                                             |
| `TRAIN-BOOKING-NOT-SAVED`          | `train:book` (`outcome` "unknown", with `bookingID`): the supplier answered, but the price of the booking could not be stored, so no price is quoted. The hold may exist: read `train:fetch:booking` with that `bookingID`, and charge the price of that response. `train:fetch:booking`: the price could not be stored yet, read again later                                                         |
| `SUPPLIER_REJECTED_SEAT`           | No seat left, or that seat is taken: search or choose again                                                                                                                                                                                                                                                                                                                                           |
| `SUPPLIER_REJECTED_PASSENGER`      | The name or identity of a passenger was refused                                                                                                                                                                                                                                                                                                                                                       |
| `INVALID_REQUEST`                  | A parameter was refused; `info.field` names it                                                                                                                                                                                                                                                                                                                                                        |
| `TRAIN-PRICE-CHANGED`              | `train:issue`: the NET price is no longer the one of the booking. Cancel it and book again                                                                                                                                                                                                                                                                                                            |
| `TRAIN-HOLD-TOO-SHORT`             | `train:issue`: less than 3 minutes of the hold are left                                                                                                                                                                                                                                                                                                                                               |
| `SUPPLIER_REJECTED`                | KAI refused it. For `train:issue` often because the seats were already released: do not keep repeating it, cancel the booking and book again                                                                                                                                                                                                                                                          |
| `TRAIN-DEPOSIT-INSUFFICIENT`       | `train:issue`: the deposit is not enough                                                                                                                                                                                                                                                                                                                                                              |
| `TRAIN-ISSUE-NOT-AVAILABLE`        | `train:issue`: issuing is not enabled for this account                                                                                                                                                                                                                                                                                                                                                |
| `TRAIN-ISSUE-IN-PROGRESS`          | An issue of this booking is under way, or its outcome is not known yet (`issue.status` `pending`). `train:issue`: "not known yet", read `train:fetch:booking`. `train:cancel` (`outcome` "rejected"): the hold was not cancelled                                                                                                                                                                      |
| `TRAIN-ISSUE-MANUAL`               | The same, while our staff is checking the issue (`issue.status` `manual`)                                                                                                                                                                                                                                                                                                                             |
| `TRAIN-ISSUE-REFUNDING`            | `train:issue` while `issue.status` is `refunding`: not issued, and the deposit of the earlier attempt is still being credited. Try again when it is `rejected`                                                                                                                                                                                                                                        |
| `TRAIN-ISSUE-NOT-SENT`             | `train:issue` (`outcome` "rejected"): the ticket was not requested from the supplier, so none was issued. A debit of the deposit that was already made is credited back automatically, usually within a few minutes: `issue.status` is `pending`, then `refunding`, then `rejected` with `errorCode` `TRAIN-NOT-ISSUED`. Issue again after `rejected`. Rarely it stays `pending` and ends as `manual` |
| `TRAIN-ISSUE-NOT-STARTED`          | `train:issue` (`outcome` "rejected"): the issue could not be recorded, or a cancel under way could not be ruled out. Nothing was debited or sent. Try again; `issue.status` can read `pending` for some minutes first                                                                                                                                                                                 |
| `TRAIN-CANCEL-IN-PROGRESS`         | `train:issue` (`outcome` "rejected"): a `train:cancel` of this booking is under way. Nothing was debited or sent, and `issue.status` is `rejected` with this code. Read `train:fetch:booking`; issue again if `orderStatus` is still "hold" when the cancel has ended                                                                                                                                 |
| `TRAIN-NOT-ISSUED`                 | `issue.errorCode`: the issue ended without a ticket and without a more specific cause, for example when the ticket was never requested from the supplier after the debit                                                                                                                                                                                                                              |
| `TRAIN-CANCEL-NOT-CHECKED`         | `train:cancel`: the state of the issue could not be read in time, so nothing was cancelled. Try again later                                                                                                                                                                                                                                                                                           |
| `TRAIN-ALREADY-ISSUED`             | `train:cancel` (`outcome` "rejected"): the ticket of this booking is issued (`issue.status` `issued`). Nothing was cancelled, whatever `orderStatus` reads: an issued ticket cannot be cancelled with this method                                                                                                                                                                                     |
| `TRAIN_CLIENT_NOT_APPROVED`        | The account is not approved for trains yet (`httpStatus` 403). `train:stations:list`, `train:schedule:list`, `train:book`, `train:seatmap`, `train:seat:change` and `train:issue` are refused; on the three that change something `outcome` is "rejected": nothing was held, changed or issued. `train:fetch:booking` and `train:cancel` still work for bookings that exist. Contact support          |
| `TRAIN_APPROVAL_UNAVAILABLE`       | The approval for trains could not be checked just now (`httpStatus` 503). Same methods and same `outcome` as `TRAIN_CLIENT_NOT_APPROVED`: nothing happened, try again later                                                                                                                                                                                                                           |

After a `train:cancel` with outcome `unknown`, "canceled" means that it worked, but "hold" does not prove that it failed. Do not use that booking any more; the hold ends at `holdUntil`.

## 💡 Integration Best Practices

1. **Performance Optimization**
   - Enable HTTP compression for all requests
   - Consider implementing response caching for destination lists
   - Use separate requests per supplier for faster hotel searches

2. **Error Handling**
   - Always check `result.status` in responses
   - Implement proper retry mechanisms for transient failures

3. **Booking Management**
   - Implement automatic booking synchronization
   - Set up monitoring for booking deadlines
   - Handle cancellation deadlines proactively

## 🔒 Security Considerations

1. **Token Management**
   - Store tokens securely
   - Implement token refresh mechanism
   - Never expose tokens in client-side code

2. **Request Signing**
   - Always include proper signatures
   - Use secure random generators for nonces
   - Implement timestamp validation

## 🆘 Support

For technical support or questions:

- Check our example implementations
- Review the [full API schema](./pub/schemas.json)
- Contact our support team (contact details in your service agreement)

---

For detailed schema definitions and data types, refer to the [Schema Reference](#schema-reference) section below.

## Request and response examples:

Consult the [example folder](./pub/example) for request and response examples.

- Auth

  - 00 - [Create Auth Token](./pub/example/00_create_token.json)

- Flight

  - 01 - [Flight Schedule List](./pub/example/01_flight_schedule_list.json)
  - 02 - [Flight Schedule Fare](./pub/example/02_flight_schedule_fare.json)
  - 03 - [Flight Book](./pub/example/03_flight_book.json)
  - 04 - [Flight Sync](./pub/example/04_flight_sync.json)
  - 05 - [Flight Cancel](./pub/example/05_flight_cancel.json)
  - 05 - [Flight Issue (success)](./pub/example/05_flight_issue_success.json)
  - 05 - [Flight Issue (error)](./pub/example/05_flight_issue.json)

- Hotel

  - 11 - [Hotel Destinations List](./pub/example/11_hotel_destinations_list.json)
  - 12 - [Hotel Search By Destination](./pub/example/12_hotel_searchby_destination.json)
  - 13 - [Hotel Fetch Detail](./pub/example/13_hotel_fetch_detail.json)
  - 14 - [Hotel Fetch Booking](./pub/example/14_hotel_fetch_booking.json)
  - 15 - [Hotel Fetch Rooms](./pub/example/15_hotel_fetch_rooms.json)
  - 16 - [Hotel Room Check Price](./pub/example/16_hotel_room_checkprice.json)
  - 17 - [Hotel Book](./pub/example/17_hotel_book.json)
  - 18 - [Hotel Cancel](./pub/example/18_hotel_cancel.json)
  - 19 - [Hotel Issue](./pub/example/19_hotel_issue.json)

- Train

  - 21 - [Train Stations List](./pub/example/21_train_stations_list.json)
  - 22 - [Train Schedule List](./pub/example/22_train_schedule_list.json)
  - 23 - [Train Book](./pub/example/23_train_book.json)
  - 23 - [Train Book (error)](./pub/example/23_train_book_error.json)
  - 23 - [Train Book (price not saved)](./pub/example/23_train_book_not_saved.json)
  - 23 - [Train Book (account not approved)](./pub/example/23_train_book_not_approved.json)
  - 24 - [Train Fetch Booking](./pub/example/24_train_fetch_booking.json)
  - 24 - [Train Fetch Booking (issue checked by our staff)](./pub/example/24_train_fetch_booking_manual.json)
  - 24 - [Train Fetch Booking (issue confirmed by our staff)](./pub/example/24_train_fetch_booking_issued_by_staff.json)
  - 24 - [Train Fetch Booking (issue rejected, deposit credited back)](./pub/example/24_train_fetch_booking_rejected.json)
  - 24 - [Train Fetch Booking (issued, answered from our record)](./pub/example/24_train_fetch_booking_from_record.json)
  - 24 - [Train Fetch Booking (read failed)](./pub/example/24_train_fetch_booking_read_failed.json)
  - 25 - [Train Seat Map](./pub/example/25_train_seatmap.json)
  - 26 - [Train Seat Change](./pub/example/26_train_seat_change.json)
  - 27 - [Train Cancel](./pub/example/27_train_cancel.json)
  - 27 - [Train Cancel (refused, issue not known yet)](./pub/example/27_train_cancel_refused.json)
  - 27 - [Train Cancel (refused, already issued)](./pub/example/27_train_cancel_already_issued.json)
  - 28 - [Train Issue (issued)](./pub/example/28_train_issue_success.json)
  - 28 - [Train Issue (not known yet)](./pub/example/28_train_issue_unknown.json)
  - 28 - [Train Issue (rejected)](./pub/example/28_train_issue_rejected.json)
  - 28 - [Train Issue (refused, cancel under way)](./pub/example/28_train_issue_cancel_in_progress.json)
  - 28 - [Train Issue (ticket not requested)](./pub/example/28_train_issue_not_sent.json)
  - 28 - [Train Issue (issued, confirmed by our staff)](./pub/example/28_train_issue_issued_by_staff.json)

Also see [full flight booking flow](./pub/example/FLIGHT_EXAMPLE_1.jsonc) and [full hotel booking flow](./pub/example/HOTEL_EXAMPLE_1.jsonc) for end-to-end request and response examples.

---

## Method Reference

### Auth

#### "token:create"

- Request Parameters
  - `username` ([`UserName`](#username-string), required) - Api credentials username
  - `password` ([`Password`](#password-string), required) - Api credentials password
  - `signature` ([`Signature`](#signature-string), required) - Api credentials computed signature
  - `profile` (Array of [`AgentProfile`](#agentprofile-object), optional) - Per-agent settings for flight methods, stored in the token. Each entry's `policy` (and optional `policyFlight`) determines the agent fee and platform fee fields added to flight prices in responses made with this token. The agent codes listed here are also used to activate any additional agents configured for the account.
  - `profileHotel` (Array of [`AgentProfile`](#agentprofile-object), optional) - Per-agent settings for hotel methods, stored in the token. Each entry's `policy` determines the agent fee and platform fee fields added to hotel room prices. `policyFlight` is not used here.
  - `profileTrain` (Array of [`AgentProfile`](#agentprofile-object), optional) - Per-agent settings for train methods, stored in the token. Each entry's `policy` determines the selling price fields. Without a `policy` (or null), or without an entry whose `code` is exactly your agent code (case-sensitive), the NET amount is the selling price and there is no error. A booking keeps the policy of the token that made it. A `policy` without `markupPercent`, or with a value outside 0 to 1000, is refused with `TRAIN-INVALID-POLICY`. `policyFlight` is not used here.

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `token` (string, required)

### Flight

#### "flight:schedule:list"

- Request Parameters
  - `carriers` ([`Carriers`](#carriers-string), optional) - Array of carrier codes. When omitted or empty, all carriers available to your agents are searched.
  - `paxCount` ([`PaxCount`](#paxcount-object), required) - Passenger counts
  - `schedules` (Array of [`Schedule`](#schedule-object), required) - Flight schedules

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `info` ([`ScheduleInfo`](#scheduleinfo-object), required)
  - `schedules` (Array of [`ScheduleResult`](#scheduleresult-object), required)

#### "flight:schedule:fare"

- Request Parameters
  - `info` ([`ScheduleFareInfoParams`](#schedulefareinfoparams-object), required)
  - `scheduleFareDetail` ([`ScheduleFareDetails`](#schedulefaredetails-object), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `info` ([`ScheduleFareInfo`](#schedulefareinfo-object), required)
  - `scheduleFareDetail` (Array of [`ScheduleFareDetailResult`](#schedulefaredetailresult-object), required)

#### "flight:fare:rules"

- Request Parameters
  - `agentCode` ([`AgentCode`](#agentcode-string), required) - Agent that offers the fare (`agentOffersFare[].agentCode`)
  - `fareRuleKeys` (string[], required) - `fareRuleKey` values from [`Fare`](#fare-object)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `fareRules` (Array of [`FareRule`](#farerule-object), required) - One entry per requested key, in request order

- Notes
  - Only fares that carry a `fareRuleKey` can be queried. Full-service carriers through PGS carry one; LCC fares do not.
  - The rules are the airline's ATPCO categories as plain text. Each category starts with `TYPE=RULE, CATEGORY=<n>` and its title, e.g. `16` `PENALTIES`, `31` `VOLUNTARY CHANGES`, `33` `VOLUNTARY REFUNDS`.
  - A key the supplier does not recognise still returns `OK`, with a short generic text instead of the fare's rules.
  - A missing or unknown `agentCode` returns an `ERROR` result.
  - See the [example](./pub/example/06_flight_fare_rules.json).

#### "flight:book"

- Request Parameters
  - `info` ([`FlightBookInfo`](#flightbookinfo-object), required)
  - `scheduleFareDetail` ([`ScheduleFareDetails`](#schedulefaredetails-object), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `pnrs` (Array of [`BookingPNR`](#bookingpnr-object), required)

#### "flight:sync", "flight:cancel", "flight:issue"

- Request Parameters
  - `bookingID` ([`BookingID`](#bookingid-string), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `pnrs` (Array of [`BookingPNR`](#bookingpnr-object), required)

- Notes
  - All three methods only act on a booking whose current status is `BOOKED`.
  - `bookingTimeLimit` can be `null` in the `flight:book` response (observed for a PGS round-trip combined fare). A `flight:sync` shortly after the booking returns it.
  - `flight:issue`: on success the PNR has `bookingStatus` `TICKETED` and carries the ticket numbers in `info.ticketNumbers` (Array of [`PaxTicketNumbers`](#paxticketnumbers-object)). This is the only method that returns ticket numbers. See the [success example](./pub/example/05_flight_issue_success.json).
  - `flight:sync`: syncing a booking that has already been issued (`TICKETED`) or cancelled returns an `ERROR` result (`"Booking Status of PNR restricted to sync"`). In the sync response each passenger's `paxID` is derived from the passenger type and names as stored by the airline (e.g. `ADTJOHNDOE`), not the `paxID` sent in `flight:book`. The synced PNR replaces the stored one, so a later `flight:issue` reports ticket numbers against these derived `paxID` values.
  - `flight:cancel`: the cancelled PNR has `bookingStatus` `CANCELLED`, or `CANCELDELAYED` when the supplier has accepted the cancellation but will complete it later.

### Hotel

#### "hotel:destinations:list"

- Request Parameters
  - `term` ([`Term`](#term-string), required) - Search term

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `destinations` (Array of Destination, required)

#### "hotel:searchby:destination"

- Request Parameters
  - `destinationKey` ([`DestinationKey`](#destinationkey-string), required)
  - `totalRooms` (number, required)
  - `totalAdults` (number, required) - Total adults, spread across the rooms
  - `totalChilds` (number, required) - Total children, spread across the rooms. Ignored when `childrenAges` is not empty
  - `totalInfants` (number, optional) - Total infants, spread across the rooms. Defaults to 0
  - `checkInDate` ([`DateYMD`](#dateymd-string), required)
  - `checkOutDate` ([`DateYMD`](#dateymd-string), required)
  - `childrenAges` ([`ChildrenAges`](#childrenages-number), optional) - Children ages per room, e.g. `[[5, 8], []]` for 2 rooms

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `searchKeyData` ([`SearchKeyData`](#searchkeydata-string), required) - Pass to `hotel:fetch:rooms`
  - `hotelLists` (Array of [`HotelResult`](#hotelresult-object), required)

- Occupancy
  - Adults, children and infants are given as totals and spread across `totalRooms`. When a total is a multiple of `totalRooms` it is split evenly; otherwise the per-room counts are rounded up, so the occupancy searched can be larger than the requested total (e.g. 3 adults in 2 rooms are searched as 2 + 2, and 1 child in 2 rooms as 1 + 1).
  - To place children per room, use `childrenAges` (see [`ChildrenAges`](#childrenages-number)). When it is omitted or empty, `totalChilds` is spread across the rooms and every child's age is taken as 8.
  - The resulting per-room occupancy is carried in `searchKeyData` and reused by `hotel:fetch:rooms`.

#### "hotel:fetch:detail"

- Request Parameters
  - `id` ([`HotelID`](#hotelid-string), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `hotelInformation` ([`HotelInformation`](#hotelinformation-object), required)

#### "hotel:fetch:rooms"

- Request Parameters
  - `id` ([`HotelID`](#hotelid-string), required)
  - `searchKeyData` (string, required)
  - `agentCodes` (Array of [`AgentCode`](#agentcode-string), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `hotelRoomInformation` (Array of [`HotelRoomInformation`](#hotelroominformation-object), required)

#### "hotel:room:checkprice"

- Request Parameters
  - `roomSelectedData` (Array of [`RoomSelected`](#roomselected-object), required)

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `hotelRoomCheckPriceResponse` ([`HotelRoomCheckPriceResponse`](#hotelroomcheckpriceresponse-object), required)

#### "hotel:book"

- Request Parameters
  - `roomSelectedData` (Array of [`RoomSelected`](#roomselected-object), required)
  - `roomGuestData` ([`RoomGuestData`](#roomguestdata-object), required)
  - `clientReference` ([`ClientReference`](#clientreference-string), required) - A request without `clientReference` returns an `ERROR` result
  - `remarkList` ([`RemarkList`](#remarklist-string), optional)
  - `doIssueImmediately` (boolean, optional) - When `true`, the supplier is asked to issue (voucher) the booking as part of this request, instead of leaving it for a separate `hotel:issue` call. Check `vendorInformation.voucherStatus` in the response. Any other value, or omitting it, only books.

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `hotelBookingResponses` (Array of [`HotelBookingResponse`](#hotelbookingresponse-object), required)

#### "hotel:fetch:booking", "hotel:cancel", "hotel:issue"

- Request Parameters
  - `agentCode` ([`AgentCode`](#agentcode-string), required)
  - `bookingID` ([`BookingID`](#bookingid-string), required)
  - `remark` (string, optional) - Only for cancel/issue

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `hotelDetailResponse` ([`HotelBookingResponse`](#hotelbookingresponse-object)) - `hotel:fetch:booking`
  - `hotelCancelResponse` ([`HotelBookingResponse`](#hotelbookingresponse-object)) - `hotel:cancel`
  - `hotelIssueResponse` ([`HotelBookingResponse`](#hotelbookingresponse-object)) - `hotel:issue`

### Train

Every train response can carry `trainError` ([`TrainError`](#trainerror-object)); see [Train Errors](#train-errors).

#### "train:stations:list"

- Request Parameters
  - `agentCode` ([`AgentCode`](#agentcode-string), optional) - Agent code. May be omitted when the account has exactly one train agent.

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `trainStations` (Array of [`TrainStation`](#trainstation-object))

#### "train:schedule:list"

- Request Parameters
  - `agentCode` ([`AgentCode`](#agentcode-string), optional) - Agent code. May be omitted when the account has exactly one train agent.
  - `originStationCode` ([`TrainStationCode`](#trainstationcode-string), required) - Departure station
  - `destinationStationCode` ([`TrainStationCode`](#trainstationcode-string), required) - Arrival station
  - `departureDate` (string, required) - Departure date, YYYY-MM-DD
  - `numberOfAdults` (integer, optional) - Number of adults, default 1
  - `numberOfInfants` (integer, optional) - Number of infants, default 0

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `trainSchedules` (Array of [`TrainSchedule`](#trainschedule-object))

#### "train:book"

- Request Parameters
  - `agentCode` ([`AgentCode`](#agentcode-string), optional) - Agent code. May be omitted when the account has exactly one train agent.
  - `clientReference` (string, required) - Your own reference, at most 64 characters. It can be used once per account, also when the attempt was rejected.
  - `journey` ([`TrainJourneySelection`](#trainjourneyselection-object), required) - The selected train
  - `booker` ([`TrainBooker`](#trainbooker-object), required) - Contact person
  - `paxes` (Array of [`TrainPax`](#trainpax-object), required) - Passengers

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `trainBookingResponse` ([`TrainBooking`](#trainbooking-object))

#### "train:fetch:booking", "train:seatmap", "train:cancel", "train:issue"

- Request Parameters
  - `bookingID` (string, optional) - `bookingID` from `train:book`. Send this or `clientReference`; `bookingID` is used when both are sent.
  - `clientReference` (string, optional) - `clientReference` that was sent in `train:book`.

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `trainDetailResponse` ([`TrainBooking`](#trainbooking-object)) - `train:fetch:booking`
  - `trainSeatmapResponse` ([`TrainSeatmap`](#trainseatmap-object)) - `train:seatmap`
  - `trainCancelResponse` ([`TrainBooking`](#trainbooking-object)) - `train:cancel`
  - `trainIssueResponse` ([`TrainBooking`](#trainbooking-object) or [`TrainIssueUnknown`](#trainissueunknown-object)) - `train:issue`

#### "train:seat:change"

- Request Parameters
  - `bookingID` (string, optional) - `bookingID` from `train:book`. Send this or `clientReference`; `bookingID` is used when both are sent.
  - `clientReference` (string, optional) - `clientReference` that was sent in `train:book`.
  - `seats` (Array of [`TrainSeatSelection`](#trainseatselection-object), required) - One seat per adult, in the order of the adults in `paxes`

- Response
  - `result` ([`RPCResult`](#rpcresult-object), required)
  - `trainSeatChangeResponse` ([`TrainBooking`](#trainbooking-object))

---

## Schema Reference

### Common Types

#### `DateYMD` (string)

Date in YYYY-MM-DD format

#### `DateTimeLocal` (string)

Date and time in YYYY-MM-DDTHH:mm format at local timezone

#### `DateTimeUTC` (string)

Date and time in YYYY-MM-DDTHH:mm format at UTC timezone

#### `AgentCode` (string)

Agent code identifier

#### `AgentCodes` (string[])

Array of agent codes

#### `BookingID` (string)

Booking identifier

#### `BookingCode` (string)

Booking code identifier

#### `BookingStatus` (string)

Values returned by the server:

- "BOOKED" - Booked (held), not yet ticketed
- "TICKETED" - Tickets issued; returned by a successful `flight:issue`
- "CANCELLED" - Returned by `flight:cancel`
- "CANCELDELAYED" - Returned by `flight:cancel` when the supplier has accepted the cancellation but will complete it later

Any other status reported by the supplier is passed through unchanged.

#### `SupplairCode` (string)

Supplier airline code identifier

#### `SupplierCode` (string)

Supplier code identifier (e.g., "MGH")

#### `VendorCode` (string)

Vendor code identifier (e.g., "QILIN")

### Response Types

#### `RPCResult` (object)

- `result` (object, required)
  - `time` (ProcessTime, required)
  - `status` (ResultStatus, required)
  - `errors` (ResultErrors, optional)

#### `ProcessTime` (object)

- `request` (number, required)
- `response` (number, required)
- `process` (number, required)
- `unit` ("ms", required)

#### `ResultStatus` (enum)

Values: "OK" | "ERROR"

#### `ResultErrors` (string[])

Array of error messages

#### `SearchKeyData` (string)

Encrypted search key data used for hotel room searches

### Flight Types

#### `JourneyType` (enum)

Values: "OW" (One Way) | "RT" (Round Trip)

#### `JourneyID` (string)

Journey identifier (e.g., "QG194~HLP~DPS")

#### `SegmentID` (string)

Segment identifier (e.g., "QG~194~~HLP~DPS~2025-04-01T17:05~2025-04-01T19:55")

#### `LegID` (string)

Leg identifier (e.g., "HLP~DPS~2025-04-01T17:05~2025-04-01T19:55")

#### `PaxType` (enum)

Passenger type. Values: "ADT" (Adult) | "CHD" (Child) | "INF" (Infant)

#### `PaxCount` (object)

- `ADT` (number, required) - Adult count, min: 1
- `CHD` (number, required) - Child count, min: 0
- `INF` (number, required) - Infant count, min: 0

#### `Schedule` (object)

- `origin` (StationCode, required)
- `destination` (StationCode, required)
- `departureDate` (DateYMD, required)
- `returnDate` (DateYMD, optional)

#### `Journey` (object)

- `journeyID` (string, required)
- `origin` (StationCode, required)
- `destination` (StationCode, required)
- `segmentIDS` (string[], required)

#### `Segment` (object)

- `segmentID` (SegmentID, required)
- `origin` (Station, required)
- `destination` (Station, required)
- `arrivalDateTime` (DateTimeLocal, required)
- `departureDateTime` (DateTimeLocal, required)
- `stopOver` (number, required)
- `operatingCarrierInfo` (CarrierInfo, required)
- `marketingCarrierInfo` (CarrierInfo, required)
- `legIDS` (LegID[], required)

#### `SegmentResult` (object)

Used in schedule fare info response

- `segmentID` (SegmentID, required)
- `operatingCarrierInfo` (CarrierInfo, required)
- `marketingCarrierInfo` (CarrierInfo, required)
- `originCode` (StationCode, required)
- `destinationCode` (StationCode, required)
- `departureDateTime` (DateTimeLocal, required)
- `arrivalDateTime` (DateTimeLocal, required)
- `arrivalTz` (number, optional) - Timezone offset for arrival
- `departureTz` (number, optional) - Timezone offset for departure

#### `Leg` (object)

- `legID` (LegID, required)
- `origin` (Station, required)
- `destination` (Station, required)
- `departureDateTime` (DateTimeLocal, required)
- `arrivalDateTime` (DateTimeLocal, required)

#### `ContactInfo` (object)

- `title` (string, required)
- `firstName` (string, required)
- `lastName` (string, required)
- `phoneNumber` (string, required)
- `email` (string, required)

#### `Pax` (object)

- `paxType` (PaxType, required)
- `paxID` (string, required) - PNRs returned by `flight:sync`, and by `flight:issue` after a sync, carry a `paxID` derived from the passenger type and names (e.g. "ADTJOHNDOE") instead of the one sent in `flight:book`
- `paxRefID` (string, optional) - Reference ID for passenger in booking. For an `INF` passenger in `flight:book`: the `paxID` of the adult the infant travels with
- `nationality` (string, required) - ISO country code (e.g., "ID"). Must not be empty for `CHD` and `INF`
- `title` (string, required) - `ADT`: "MR", "MRS" or "MS". `CHD` and `INF`: "MSTR" or "MISS" ("MR" and "MRS" sent for a child or infant are converted to "MSTR" and "MISS"). Any other combination is rejected
- `firstName` (string, required)
- `lastName` (string, required)
- `dob` (DateYMD, required) - Date of birth. Must not be empty for `CHD` and `INF`
- `identityNumber` (string, optional) - National identity number. Forwarded to the airline only when `nationality` is "ID"
- `passport` ([`Passport`](#passport-object), optional) - Forwarded to the airline only when `passport.number` is not empty
- `staffIdentityNumber` (string, optional) - Staff identity number, forwarded to the airline as a passenger document when not empty
- `freeCheckinBaggage` (FreeCheckinBaggage[], optional)

#### `Passport` (object)

- `number` (string, required) - Passport number
- `countryOfIssuer` (string, optional) - ISO country code of the issuing country
- `expired` (DateYMD, required) - Passport expiry date

#### `FreeCheckinBaggage` (object)

- `baggageRoute` (string, required) - Route code (e.g., "HLP-DPS")
- `baggageWeight` (string, required) - Weight value (e.g., "15")
- `baggageUnit` (string, required) - Weight unit (e.g., "KG")

### Booking Types

#### `BookingPNR` (object)

- `supplairCode` (SupplairCode, required)
- `agentCode` (AgentCode, required)
- `info` (BookingInfo, required)
- `bookingSummary` (BookingFareSummary, required)
- `bookingTimeLimit` (DateTimeUTC, nullable, required) - Deadline for ticket issuance. Can be `null` in the `flight:book` response; `flight:sync` returns it
- `bookingDateTime` (DateTimeUTC, required)
- `scheduleFareDetail` (ScheduleFareDetailResult[], required)
- `bookingID` (BookingID, required)
- `bookingStatus` (BookingStatus, required)
- `bookingCode` (BookingCode, required)

#### `BookingInfo` (object)

- `contactInfo` (ContactInfo, required)
- `paxs` (Pax[], required)
- `journeys` (BookingJourney[], required)
- `segments` (SegmentResult[], required)
- `ticketNumbers` ([`PaxTicketNumbers`](#paxticketnumbers-object)[], optional) - Returned only by a successful `flight:issue`

#### `PaxTicketNumbers` (object)

Ticket numbers of one passenger, returned by `flight:issue`. A passenger for whom the supplier returned no ticket is not listed.

- `paxID` (string, required) - `paxID` of the passenger in the stored PNR (`info.paxs[].paxID`): the one sent in `flight:book`, or the derived one (e.g. "ADTJOHNDOE") if the booking was synced before issuing
- `segmentTicketNumbers` ([`SegmentTicketNumber`](#segmentticketnumber-object)[], required)

#### `SegmentTicketNumber` (object)

- `ticketNumber` (string, nullable, required) - Ticket number. May be `null` when the supplier does not return a ticket number
- `segmentIDS` (SegmentID[], required) - Segments covered by this ticket

#### `BookingJourney` (object)

- `journeyID` (JourneyID, required)
- `originCode` (StationCode, required)
- `destinationCode` (StationCode, required)
- `segmentIDS` (SegmentID[], required)

#### `BookingFareSummary` (object)

- `totalBaseFare` (number, required)
- `totalTax` (number, required)
- `totalFare` (number, required)
- `agentIssuedFee` (number, optional)
- `agentSellingFare` (number, optional)
- `agentServiceFee` (number, optional)
- `agentServiceFeePPN` (number, optional)
- `NTSA` (number, required)
- `totalPrepaidBaggage` (number, required)
- `totalNTA` (number, required)
- `wholesalerFee` (number, required)
- `platformFeeAmount` (number, optional) - Sum of `scheduleFareDetail[].fareSummary.platformFeeAmount`. Present only when greater than 0
- `discountCBDAmount` (number, optional) - Sum of `scheduleFareDetail[].fareSummary.discountCBDAmount`. Present only when greater than 0
- `TOPSellingFare` (number, optional) - Sum of `scheduleFareDetail[].fareSummary.TOPSellingFare`. Present only when greater than 0

### Fare Types

#### `Fare` (object)

- `fareCode` (string, required)
- `fareBasisCode` (string, required)
- `fareGroupCode` (FareGroupCode, required)
- `seatAvailable` (number, required)
- `baggageFree` (BaggageFree, required)
- `canBuyAdditionalBaggage` (boolean, required)
- `fareRuleKey` (string, optional) - Opaque key for [`flight:fare:rules`](#flightfarerules). Present only on fares whose supplier provides fare rules (full-service carriers through PGS); absent on LCC fares
- `currencyCode` (string, required)
- `agentOffersFare` (AgentOffers[], required)

#### `FareRule` (object)

Fare rules of one fare, returned by `flight:fare:rules`.

- `fareRuleKey` (string, required) - The requested `fareRuleKey`
- `fareRuleText` (string, required) - Plain-text rules; each category starts with a line `TYPE=RULE, CATEGORY=<n>` followed by its title

#### `BaggageFree` (object)

- `weight` (string, required) - Weight value (e.g., "15")
- `unit` (string, required) - Weight unit (e.g., "KG")

#### `FareGroupCode` (enum)

Fare class codes. Values:

- "E" - Economy
- "PE" - Premium Economy
- "B" - Business
- "F" - First
- "PF" - Premium First

#### `AgentOffers` (object)

- `agentCode` (AgentCode, required)
- `supplairCode` (SupplairCode, required)
- `isSupportNKRI` (boolean, optional)
- `offers` (Offer[], required)

#### `Offer` (object)

- `paxType` (PaxType, required)
- `baseFare` (number, required)
- `totalTax` (number, required)
- `totalFare` (number, required)
- `agentServiceFee` (number, required)
- `agentServiceFeePPN` (number, required)
- `agentIssuedFee` (number, optional)
- `agentSellingFare` (number, required)
- `platformFee` (number, optional) - Platform fee rate as a fraction (e.g. 0.02 = 2%), from the token `profile`
- `platformFeeAmount` (number, optional) - `totalFare` x `platformFee`, rounded
- `discountCBD` (number, optional) - CBD discount rate as a fraction, from the token `profile`
- `discountCBDAmount` (number, optional) - `totalFare` x `discountCBD`, rounded. Informational; not subtracted from `TOPSellingFare`
- `TOPSellingFare` (number, optional) - `agentSellingFare` + `platformFeeAmount`

#### `FareDetail` (object)

- `paxType` (PaxType, required)
- `price` (FarePrice, required)
- `fareComponent` (FareComponent[], optional)
- `paxRefID` (string, optional) - Reference to passenger ID

#### `FarePrice` (object)

- `baseFare` (number, required)
- `taxs` (FareTax[], required)
- `totalTax` (number, required)
- `totalPublishFare` (number, optional)
- `agentServiceFee` (number, optional)
- `agentServiceFeePPN` (number, optional)
- `agentIssuedFee` (number, optional)
- `agentSellingFare` (number, optional)
- `platformFee` (number, optional) - Platform fee rate as a fraction (e.g. 0.02 = 2%), from the token `profile`
- `platformFeeAmount` (number, optional) - `totalPublishFare` x `platformFee`, rounded
- `discountCBD` (number, optional) - CBD discount rate as a fraction, from the token `profile`
- `discountCBDAmount` (number, optional) - `totalPublishFare` x `discountCBD`, rounded. Informational; not subtracted from `TOPSellingFare`
- `TOPSellingFare` (number, optional) - `agentSellingFare` + `platformFeeAmount`

#### `FareComponent` (object)

- `fareGroupCode` (FareGroupCode, required)
- `fareCode` (string, required)
- `fareBasisCode` (string, required)
- `segmentID` (SegmentID, required)

#### `FareTax` (object)

- `taxCode` (string, required) - Tax code (e.g., "SC", "IWJR", "PSC", "VAT", "VS")
- `taxFare` (number, required)

#### `FareSummary` (object)

- `totalBaseFare` (number, required)
- `totalTax` (number, required)
- `totalFare` (number, required)
- `totalPrepaidBaggage` (number, optional)
- `agentServiceFee` (number, optional)
- `agentServiceFeePPN` (number, optional)
- `agentIssuedFee` (number, optional)
- `agentSellingFare` (number, optional)
- `platformFeeAmount` (number, optional) - Sum of `fareDetails[].price.platformFeeAmount`
- `discountCBDAmount` (number, optional) - Sum of `fareDetails[].price.discountCBDAmount`
- `TOPSellingFare` (number, optional) - Sum of `fareDetails[].price.TOPSellingFare`

#### `FareSSR` (object)

Special Service Request for baggage

- `ssrType` (string, required) - Type of SSR (e.g., "BAGGAGE")
- `ssrCode` (string, required)
- `ssrText` (string, required)
- `ssrPrice` (number, required)
- `ssrRoute` (string, required)
- `ssrWeight` (string, required)
- `ssrUnit` (string, required)

#### `FareSegmentSSR` (object)

- `segmentID` (SegmentID, required)
- `ssrs` (FareSSR[], required)

#### `JourneySegmentFare` (object)

- `journeyID` (JourneyID, required)
- `segmentFares` (SegmentFare[], required)

#### `SegmentFare` (object)

- `segmentID` (SegmentID, required)
- `fares` (Fare[], required)

#### `SegmentFareSelection` (object)

Used in schedule fare request/booking params

- `fareGroupCode` (FareGroupCode, required)
- `fareCode` (string, required)
- `fareBasisCode` (string, required)
- `segmentID` (SegmentID, required)

### Carrier Types

#### `Carrier` (string)

Carrier code (e.g., "QG", "GA")

#### `CarrierCode` (string)

Carrier/airline code identifier

#### `FlightNumber` (string)

Flight number (e.g., "194")

#### `CarrierInfo` (object)

- `carrierCode` (CarrierCode, required)
- `flightNumber` (FlightNumber, required)
- `opSuffix` (string, optional)

#### `Carriers` (string[])

Array of carrier codes

### Station Types

#### `Station` (object)

- `code` (StationCode, required)
- `tz` (number | "?", required)

#### `StationCode` (string)

Station code identifier

### Hotel Types

#### `HotelID` (string)

Hotel ID identifier (hashed/encrypted ID)

#### `Destination` (object)

- `destinationName` (string, required) - Destination name (e.g., "Malang")
- `destinationText` (string, required) - Full destination text (e.g., "Malang, Indonesia")
- `destinationKey` (DestinationKey, required) - Encrypted destination key for searches
- `countryCode` (string, required) - ISO country code (e.g., "ID")

#### `HotelResult` (object)

Hotel search result from `hotel:searchby:destination`

- `id` (HotelID, required)
- `name` (string, required)
- `description` (string, required)
- `address` (string, required)
- `destinationName` (string, required)
- `countryName` (string, required)
- `countryCode` (string, required)
- `star` (number, required) - Hotel star rating (1-5)
- `latitude` (number, required)
- `longitude` (number, required)
- `pictureUrl` (string, nullable)
- `agentSellingPrice` (AgentSellingPrice[], required)

#### `AgentSellingPrice` (object)

- `agentCode` (AgentCode, required)
- `vendorCode` (VendorCode, required)
- `lowestPrice` (LowestPrice, required)

#### `LowestPrice` (object)

- `currencyCode` (string, required) - e.g., "IDR"
- `totalPrice` (number, required)
- `supplierCode` (SupplierCode, required)
- `typeOfRate` (string, required) - e.g., "AG"

#### `HotelInformation` (object)

Hotel detail from `hotel:fetch:detail`

- `id` (HotelID, required)
- `name` (string, required)
- `description` (string, required)
- `address` (string, required)
- `destinationName` (string, required)
- `countryName` (string, required)
- `countryCode` (string, required)
- `star` (number, required)
- `latitude` (number, required)
- `longitude` (number, required)
- `pictureUrls` (string[], required)
- `phoneNumber` (string, optional)
- `fax` (string, optional)
- `websiteUrl` (string, optional)
- `checkinInfo` (string, required) - Check-in time (e.g., "14:00:00")
- `checkoutInfo` (string, required) - Check-out time (e.g., "12:00:00")
- `facilityList` (string[], required)
- `roomFacilityList` (string[], required)
- `amenityList` (string[], required)
- `attractionList` (string[], required)
- `locationList` (string[], required)
- `typeOfRate` (string, required)
- `supplierCode` (SupplierCode, required)

#### `HotelRoomInformation` (object)

Room information from `hotel:fetch:rooms`

- `hotelID` (HotelID, required)
- `agentCode` (AgentCode, required)
- `supplierCode` (SupplierCode, required)
- `checkInDate` (DateYMD, required)
- `checkOutDate` (DateYMD, required)
- `numberOfNights` (number, required)
- `totalNumberOfRooms` (number, required)
- `roomCombinationType` (RoomCombinationType, required)
- `roomIndexCombinationList` (RoomIndexCombination[], required)
- `roomInformations` (RoomInformation[], required)
- `typeOfRate` (string, required)

#### `RoomCombinationType` (string)

The value is passed through unchanged from the hotel supplier, so treat it as an open string. Known values:

- "FixedRoomCombination" - Must select specific room combinations (the value seen in the examples)
- "FreeRoomCombination" - Flexible room selection
- "IdenticalRoomCombination" - All rooms must be same type
- "FlexibleRoomCombination" - Listed in an earlier version of the OpenRPC schema

#### `RoomIndexCombination` (object)

- `numberOfRooms` (number, required)
- `roomNumber` (number, required)
- `roomGroup` (number, required)
- `roomIndexSequence` (number[], required) - Array of valid room indices

#### `RoomInformation` (object)

- `roomIndex` (number, required)
- `roomID` (string, required) - Room identifier/key
- `roomName` (string, required)
- `roomDescription` (string, required)
- `roomSize` (string, required)
- `roomMaxOccupancy` (number, required)
- `roomBoardCode` (string, required) - e.g., "RO" (Room Only), "BDBF" (Breakfast)
- `roomBoardInclusion` (string, required) - e.g., "Room Only", "Breakfast"
- `roomPrice` (RoomPrice, required)
- `roomBed` (RoomBed, required)
- `roomAmenities` (string[], required)
- `roomSupplementList` (object[], required)
- `roomCancellationPolicyList` (RoomCancellationPolicyList, required)
- `nightlyRates` (number[], optional) - Price per night breakdown

#### `RoomPrice` (object)

- `currencyCode` (string, required)
- `totalPrice` (number, required)
- `supplierNTA` (number, optional) - Supplier net amount
- `agentServiceFee` (number, optional)
- `agentServiceFeePPN` (number, optional)
- `agentIssuedFee` (number, optional)
- `agentSellingFare` (number, optional)
- `TOPSellingFare` (number, optional) - `agentSellingFare` + `platformFeeAmount`
- `platformFee` (number, optional) - Platform fee rate as a fraction (e.g. 0.02 = 2%), from the token `profileHotel`
- `platformFeeAmount` (number, optional) - `totalPrice` x `platformFee`, rounded
- `discountCBD` (number, optional) - CBD discount rate as a fraction, from the token `profileHotel`
- `discountCBDAmount` (number, optional) - Informational; not subtracted from `TOPSellingFare`

#### `RoomBed` (object)

- `bedCount` (string, required) - Number of beds or "N/A"
- `bedType` (string, required) - Bed type or "N/A"
- `bedText` (string, required) - Bed description or "N/A"

#### `RoomCancellationPolicyList` (object)

- `isCancellable` (boolean, required)
- `lastCancellationDeadline` (string, required) - ISO datetime
- `defaultPolicy` (string, required)
- `autoCancellationText` (string, required)
- `textualPolicyList` (string[], required)
- `noShowCharges` (object[], required)
- `roomCancellationCharges` (RoomCancellationCharge[], required)

#### `RoomCancellationCharge` (object)

- `fromDate` (string, required) - ISO datetime
- `toDate` (string, required) - ISO datetime
- `chargeType` (string, required) - e.g., "Percentage"
- `currencyCode` (string, required)
- `chargeAmount` (number, required) - Charge percentage or amount

#### `RoomSelected` (object)

- `agentCode` (AgentCode, required)
- `hotelID` (HotelID, required)
- `roomIDS` (RoomID[], required) - One entry per room number, each sent to the supplier as-is (e.g. for 2 rooms: `[{roomNumber: 1, roomID: X}, {roomNumber: 2, roomID: X}]`)

#### `RoomID` (object)

- `roomNumber` (number, required) - Room number in booking
- `roomID` (string, required) - Room identifier from room search. The same `roomID` may be repeated for several room numbers (e.g. two rooms of the same type)
- `roomPriceKey` (string, optional) - Room price key

#### `RoomHolder` (object)

Contact person for hotel booking

- `firstName` (string, required)
- `lastName` (string, required)
- `email` (string, optional)
- `phone` (string, optional)

#### `RoomGuest` (object)

- `roomNumber` (number, required) - Room number (1-indexed)
- `type` (RoomGuestType, required)
- `title` (string, required) - e.g., "MR", "MRS", "MS"
- `firstName` (string, required)
- `lastName` (string, required)
- `age` (number, optional) - Guest age, forwarded to the supplier when present (e.g. for children)

#### `RoomGuestType` (enum)

Values: "ADT" (Adult) | "CHD" (Child)

#### `RoomGuestData` (object)

- `roomHolder` (RoomHolder, required)
- `roomGuestList` (RoomGuest[], required)

#### `SupplierInformation` (object)

- `supplierCode` (SupplierCode, required)
- `typeOfRate` (string, required)
- `supplierTripId` (string, optional)
- `supplierUpstreamVoucherCode` (string, optional)
- `supplierUpstreamRef` (string, optional)
- `supplierUpstreamConfirmationCode` (string, optional)
- `supplierConfirmationCode` (string, optional)
- `creationDate` (string, nullable)
- `creationUser` (string, nullable)
- `currencyCode` (string, nullable)
- `pendingAmount` (number, nullable)
- `invoiceCompany` (string, nullable)
- `modificationPolicies` (object, nullable)

#### `VendorInformation` (object)

- `vendorCode` (VendorCode, required)
- `locatorCode` (string, required)
- `toSupplierRef` (string, required)
- `fromClientRef` (string, required)
- `bookedAt` (string, required) - ISO datetime
- `voucheredAt` (string, nullable)
- `cancelledAt` (string, nullable)
- `bookingStatus` (string, required) - e.g., "CONFIRMED"
- `voucherStatus` (string, nullable) - e.g., "VOUCHERED"
- `cancelStatus` (string, nullable) - e.g., "CANCELLED"

#### `HotelBookingResponse` (object)

Response from `hotel:book`

- `agentCode` (AgentCode, required)
- `bookingID` (BookingID, required)
- `supplierInformation` (SupplierInformation, required)
- `vendorInformation` (VendorInformation, required)
- `hotelInformation` (HotelBookingInfo, required)
- `hotelRoomInformation` (HotelBookingRoomInfo[], required)
- `hotelRoomGuestData` (RoomGuestData, required)
- `roomCombinationType` (RoomCombinationType, required)
- `roomIndexCombinationList` (RoomIndexCombination[], required)
- `remarkList` (RemarkList, required)

#### `HotelBookingInfo` (object)

Hotel info in booking response

- `id` (string, required) - Supplier hotel ID
- `name` (string, required)
- `description` (string, required)
- `address` (string, required)
- `star` (number, required)
- `checkInDate` (DateYMD, required)
- `checkInInfo` (string, required)
- `checkOutDate` (DateYMD, required)
- `checkOutInfo` (string, required)
- `countryCode` (string, required)
- `countryName` (string, required)
- `destinationName` (string, required)
- `latitude` (number, required)
- `longitude` (number, required)
- `pictureUrl` (string, required)
- `norms` (string[], required)

#### `HotelBookingRoomInfo` (object)

- `roomIndex` (number, required)
- `roomID` (string, required)
- `roomName` (string, required)
- `roomBoardInclusion` (string, required)
- `roomSupplementList` (object[], nullable)
- `roomPrice` (RoomPrice, required)
- `roomNote` (string, nullable)
- `numberOfRooms` (number, required)
- `numberOfAdults` (number, required)
- `numberOfChildrens` (number, required)
- `numberOfInfants` (number, required)
- `roomCancellationPolicyList` (RoomCancellationPolicyList, required)

#### `HotelRoomCheckPriceResponse` (object)

Response from `hotel:room:checkprice`

- `hotelID` (object, required)
  - `supplierCode` (SupplierCode, required)
  - `hotelID` (string, required) - Supplier hotel ID
- `agentCode` (AgentCode, required)
- `supplierCode` (SupplierCode, required)
- `checkInDate` (DateYMD, required)
- `checkOutDate` (DateYMD, required)
- `numberOfNights` (number, required)
- `totalNumberOfRooms` (number, required)
- `roomCombinationType` (RoomCombinationType, required)
- `roomIndexCombinationList` (RoomIndexCombination[], required)
- `roomInformations` (RoomInformation[], required)

### Train Types

#### `TrainStationCode` (string)

Station code from `train:stations:list` (e.g. 'GMR')

#### `TrainStation` (object)

Train station

- `stationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `stationName` (string, required) - Station name
- `cityName` (string, nullable, optional) - City name, null when unknown

#### `TrainFare` (object)

Fare of one passenger of this type. The KAI service fee is not included: the amount to charge is `price` in the `train:book` response.

- `paxType` ("ADT" | "INF", required)
- `amount` (number, nullable, required) - NET fare per passenger. When null, the selling price fields are absent
- `agentServiceFee` (number, optional) - Agent markup amount, from `markupPercent`
- `agentServiceFeePPN` (number, optional) - Always 0 for trains
- `agentIssuedFee` (number, optional) - Same amount as `agentServiceFee`
- `agentSellingFare` (number, optional) - NET amount plus `agentServiceFee`
- `platformFee` (number, optional) - Platform fee rate as a fraction (e.g. 0.01 = 1%), from the token profileTrain
- `platformFeeAmount` (number, optional) - Platform fee amount
- `discountCBD` (number, optional) - CBD discount rate as a fraction, from the token profileTrain
- `discountCBDAmount` (number, optional) - CBD discount amount (informational, not subtracted from `TOPSellingFare`)
- `TOPSellingFare` (number, optional) - Selling price: `agentSellingFare` plus `platformFeeAmount`

#### `TrainSchedule` (object)

One subclass of one train

- `agentCode` ([`AgentCode`](#agentcode-string), required)
- `supplierCode` ([`SupplierCode`](#suppliercode-string), optional)
- `trainNo` (string, required) - Train number (e.g. '134B')
- `trainName` (string, required) - Train name (e.g. 'PARAHYANGAN')
- `trainClass` (string, nullable, optional) - Class code (e.g. 'EKS', 'BIS', 'EKO'). In a booking, null when it was not sent in `train:book`
- `trainSubClass` (string, required) - Subclass code (e.g. 'CB')
- `originStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `destinationStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `departureDate` (string, required) - Local date
- `departureTime` (string, required) - Local time, HH:mm
- `arrivalDate` (string, required) - Local date
- `arrivalTime` (string, required) - Local time, HH:mm
- `vendorId` (number, nullable, optional) - Pass it on in `journey` of `train:book`
- `availableSeats` (number, nullable, optional) - Number of seats left. null means plenty, not zero
- `availability` (string, optional) - The supplier's own text (e.g. '39' or 'Available')
- `journeyType` (string, optional) - Set by the supplier, can be ignored
- `exceedBookingTime` (boolean, optional) - true: too close to departure, a booking will be refused
- `fares` (Array of [`TrainFare`](#trainfare-object), required)

#### `TrainJourneySelection` (object)

The selected train, copied from a `TrainSchedule`

- `originStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `destinationStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `departureDate` (string, required) - YYYY-MM-DD
- `trainNo` (string, required) - Train number
- `trainSubClass` (string, required) - Subclass code
- `trainClass` (string, optional) - Class code, echoed in the booking
- `vendorId` (number, nullable, optional) - `vendorId` of the schedule

#### `TrainBooker` (object)

Contact person of the booking

- `title` ("MR" | "MRS" | "MS", required) - MR, MRS or MS
- `fullName` (string, required) - Full name
- `phoneNumber` (string, required) - Phone number
- `email` (string, required) - Email address

#### `TrainPax` (object)

Passenger in `train:book`. 1 to 4 adults, not more infants than adults, and no identity number twice.

- `paxType` ("ADT" | "INF", required) - ADT (adult) or INF (infant, younger than 3 on the departure date)
- `fullName` (string, required) - Name as on the identity document, 3 to 30 characters
- `identityType` ("KTP" | "PASSPORT", required) - Type of identity document
- `identityNumber` (string, required) - KTP: 16 digits. PASSPORT: 1 to 50 letters or digits
- `dob` (string, optional) - Date of birth, YYYY-MM-DD. Required for INF

#### `TrainSeat` (object)

Assigned seat

- `wagonClass` (string, required) - Wagon class, can differ from `trainClass` (e.g. 'PRE')
- `wagonNo` (string, required) - Wagon number
- `seat` (string, required) - Seat (e.g. '1B')
- `label` (string, optional) - Printable label (e.g. 'PRE-3 / 1B')

#### `TrainBookedPax` (object)

Passenger of a booking

- `paxType` ("ADT" | "INF", required)
- `fullName` (string, required) - Full name
- `identityNumber` (string, nullable, optional) - Absent in `trainIssueResponse`, and in a `trainDetailResponse` with `answeredFrom` 'record'
- `seat` ([`TrainSeat`](#trainseat-object), nullable, optional)

#### `TrainBookedJourney` (object)

The booked train

- `supplierCode` ([`SupplierCode`](#suppliercode-string), optional)
- `trainNo` (string, required) - Train number (e.g. '134B')
- `trainName` (string, required) - Train name (e.g. 'PARAHYANGAN')
- `trainClass` (string, nullable, optional) - Class code (e.g. 'EKS', 'BIS', 'EKO'). In a booking, null when it was not sent in `train:book`
- `trainSubClass` (string, required) - Subclass code (e.g. 'CB')
- `originStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `destinationStationCode` ([`TrainStationCode`](#trainstationcode-string), required)
- `departureDate` (string, required) - Local date
- `departureTime` (string, required) - Local time, HH:mm
- `arrivalDate` (string, required) - Local date
- `arrivalTime` (string, required) - Local time, HH:mm

#### `TrainPrice` (object)

Price of the whole booking. The selling price is fixed by the first response that carries a price and does not change afterwards. `currency`, `basicFare` and `additionalFee` can be absent for a ticket that our staff confirmed (`issue.confirmedBy` 'staff'): in its `trainIssueResponse`, and in a `trainDetailResponse` with `answeredFrom` 'record'.

- `currency` (string, e.g. "IDR", optional)
- `basicFare` (number, optional) - NET fare of all passengers
- `additionalFee` (number, optional) - KAI service fee
- `totalPrice` (number, required) - NET total at the supplier now: `basicFare` + `additionalFee`
- `netPrice` (number, required) - NET total the selling price was made from
- `agentServiceFee` (number, optional) - Agent markup amount, from `markupPercent`
- `agentServiceFeePPN` (number, optional) - Always 0 for trains
- `agentIssuedFee` (number, optional) - Same amount as `agentServiceFee`
- `agentSellingFare` (number, optional) - NET amount plus `agentServiceFee`
- `platformFee` (number, optional) - Platform fee rate as a fraction (e.g. 0.01 = 1%), from the token profileTrain
- `platformFeeAmount` (number, optional) - Platform fee amount
- `discountCBD` (number, optional) - CBD discount rate as a fraction, from the token profileTrain
- `discountCBDAmount` (number, optional) - CBD discount amount (informational, not subtracted from `TOPSellingFare`)
- `TOPSellingFare` (number, required) - Selling price: `agentSellingFare` plus `platformFeeAmount`

#### `TrainOrderStatus` (string)

Order status at the supplier. Known values: 'hold', 'booked' (being issued, outcome not known yet), 'issued', 'canceled', 'expired', 'failed'. Treat it as an open string. In a `trainDetailResponse` with `answeredFrom` 'record' it is 'issued' and comes from the server's record, not from the supplier. After an issue whose outcome is not known, 'hold', 'canceled' and 'expired' do not prove that no ticket was issued: go by `issue.status`.

#### `TrainIssueStatus` (object)

Last issue of a booking. When it disagrees with `orderStatus`, `issue.status` wins: with 'pending' or 'manual', an `orderStatus` of 'hold', 'canceled' or 'expired' does not prove that no ticket was issued, and with 'issued' the ticket exists whatever `orderStatus` says. There is one exception: when `issue` is null or 'rejected' but `orderStatus` is 'issued' or 'booked', a ticket may exist. Do not refund then, contact support.

- `status` ("pending" | "issued" | "refunding" | "rejected" | "manual", required) - 'pending': outcome not known yet, read again later; becomes 'issued', 'rejected' (through 'refunding') or, after about 6 hours at most, 'manual'. 'issued': ticket issued; with `confirmedBy` 'staff' our staff confirmed it after 'manual'. 'refunding': certainly not issued, the deposit is still being credited; becomes 'rejected' or 'manual'. 'rejected': certainly not issued and nothing is owed. 'manual': being checked by our staff, without a time limit; the deposit is not credited before that, and it becomes 'issued' or 'rejected' later. While it is 'pending' or 'manual', and once it is 'issued', `train:cancel` is refused.
- `amount` (number, optional) - Deposit amount of this issue (`price.TOPSellingFare` of the booking). Absent when the account is not debited
- `confirmedBy` ("staff", optional) - Only with 'issued', when our staff confirmed the ticket after 'manual': they saw the booking paid although the order does not show it. `orderStatus` can then stay 'hold', 'canceled' or 'expired'. Absent for a ticket that the supplier reported
- `kaiBookingCode` (string, optional) - Only with `confirmedBy`: the KAI booking code that our staff read, the one to print on the ticket
- `errorCode` (string, optional) - Why it was not issued ('rejected' and 'refunding')
- `message` (string, optional) - Text of `errorCode`

#### `TrainBooking` (object)

Train booking (used for book, fetch:booking, seat:change, cancel, and an issued `train:issue`). For a ticket that our staff confirmed (`issue.confirmedBy` 'staff'), `trainIssueResponse` is the booking as the server stored it, with `orderStatus` 'issued' and the `kaiBookingCode` that our staff read: it was not read again from the supplier after the payment, and `supplierCode`, `bookingCode`, `journey` and `paxes` are absent when the supplier could not be read at the time of that confirmation. A `trainDetailResponse` with `answeredFrom` 'record' is the booking as the server stored it too: what a repeated `train:issue` answers, with `issue` added

- `bookingID` (string, required) - Unique booking identifier
- `clientReference` (string, required) - Client reference sent in `train:book`
- `agentCode` ([`AgentCode`](#agentcode-string), required)
- `supplierCode` ([`SupplierCode`](#suppliercode-string), optional)
- `orderId` (string, required) - Order identifier at the supplier
- `orderStatus` ([`TrainOrderStatus`](#trainorderstatus-string), required)
- `holdUntil` (string, optional) - Latest end of the hold, with UTC offset. KAI can release the seats earlier: `train:issue` then answers `SUPPLIER_REJECTED` although `orderStatus` is still 'hold'
- `bookingCode` (string, optional) - Booking code of the supplier
- `kaiBookingCode` (string, nullable, optional) - KAI booking code: the one to print on the ticket
- `journey` ([`TrainBookedJourney`](#trainbookedjourney-object), optional)
- `paxes` (Array of [`TrainBookedPax`](#trainbookedpax-object), optional)
- `price` ([`TrainPrice`](#trainprice-object), required)
- `priceChanged` (boolean, required) - `price.totalPrice` is no longer `price.netPrice`. Such a booking cannot be issued
- `issue` ([`TrainIssueStatus`](#trainissuestatus-object), nullable, optional) - Only in `trainDetailResponse`. null: no issue has reached the server
- `answeredFrom` ("record", optional) - Only in `trainDetailResponse`, and only when the supplier could not be read while `issue.status` is 'issued': the booking is then answered from the server's own record, with `orderStatus` 'issued', and nothing in it was read from the supplier now. Absent in every answer that was read from the supplier

#### `TrainIssueUnknown` (object)

The outcome of the issue is not known yet: the ticket may have been issued

- `bookingID` (string, optional) - Unique booking identifier
- `orderStatus` ("booked", required) - Always 'booked'
- `issueOutcome` ("unknown", required) - Always 'unknown'

#### `TrainSeatSelection` (object)

Requested seat

- `wagonClass` (string, required) - Wagon class from `train:seatmap`
- `wagonNo` (string, required) - Wagon number from `train:seatmap`
- `seat` (string, required) - `seatNumber` from `train:seatmap` (e.g. '1C')

#### `TrainSeatCell` (object)

Seat in a wagon

- `row` (number, required) - Row position in the wagon
- `col` (number, required) - Column position in the wagon; a gap is the aisle
- `seatRow` (string, optional) - Printed row
- `seatCol` (string, optional) - Printed column letter
- `seatNumber` (string, required) - Seat number (e.g. '1C')
- `subclass` (string, optional) - Subclass code
- `occupied` (boolean, required) - true: taken

#### `TrainWagon` (object)

Wagon with its seats

- `wagonClass` (string, required) - Wagon class
- `wagonNo` (string, required) - Wagon number
- `seats` (Array of [`TrainSeatCell`](#trainseatcell-object), required)

#### `TrainSeatmap` (object)

Seat map of a booked train

- `bookingID` (string, required) - Unique booking identifier
- `wagons` (Array of [`TrainWagon`](#trainwagon-object), required)

#### `TrainError` (object)

Details of a failed train request

- `errorCode` (string, required) - Error code, an open list: handle the codes you know and rely on `outcome` for the rest. `TRAIN-NOT-ENABLED`: trains are not enabled for this account. `TRAIN_CLIENT_NOT_APPROVED`: the account is not approved for trains yet; searching, booking, the seat map, seat changes and issuing are refused and did nothing, reading and cancelling an existing booking still work. `TRAIN_APPROVAL_UNAVAILABLE`: that approval could not be checked just now, try again later
- `message` (string, required) - Human readable text
- `outcome` ("rejected" | "unknown", optional) - Only for methods that change something. 'rejected': it certainly did not happen. 'unknown': it may have happened, read the booking before anything else. The same `errorCode` can come with either value, depending on the method
- `bookingID` (string, optional) - The booking concerned, when there is one
- `httpStatus` (integer, optional) - HTTP status of the supplier, when it answered
- `info` (object, optional) - Extra details, when there are any. Can be empty
  - `field` (string, optional) - The parameter that was refused
  - `orderStatus` ([`TrainOrderStatus`](#trainorderstatus-string), optional)
  - `bookingCode` (string, optional) - Booking code of the supplier
  - `cancellations` (Array of object, optional) - Result per booking code
  - `ref` (string, optional) - Reference to quote to our support

### Other Types

#### `ClientReference` (string)

Client reference identifier

#### `ChildrenAges` (number[][])

Children ages PER ROOM: one array per room (length = `totalRooms`), each holding the ages of the children in that room; use `[]` for a room without children, e.g. `[[5, 8], []]` for 2 rooms. When not empty, the number of children in each room is the length of its array (`totalChilds` is then ignored). A flat array such as `[5, 8]` is not accepted. When omitted or empty, `totalChilds` is spread across the rooms and every child's age is taken as 8.

#### `RemarkList` (string[])

Array of remarks

#### `Term` (string)

Search term

#### `DestinationKey` (string)

Destination key identifier

### Auth Types

#### `UserName` (string)

Api credentials username

#### `Password` (string)

Api credentials password

#### `Signature` (string)

Api credentials computed signature `md5(username + password + pre-shared-key)`

#### `AgentProfile` (object)

Per-agent settings passed to `token:create` in `profile` (flight), `profileHotel` (hotel) or `profileTrain` (train).

- `code` (AgentCode, required)
- `policy` ([`AgentPricingPolicy`](#agentpricingpolicy-object), nullable, optional)
- `policyFlight` ([`FlightPricingPolicy`](#flightpricingpolicy-object), nullable, optional) - Only used in `profile`

#### `AgentPricingPolicy` (object)

Values may be numbers or numeric strings. Without `markupPercent` the policy is not applied (for flights, unless a `policyFlight` entry matches), so send `markupPercent` even when there is no markup (use 0). For trains such a policy is refused. Give `platformFee` and `discountCBD` as well (use 0 when not applicable).

- `markupPercent` (number, optional) - Agent markup in percent (e.g. 4 = 4%), returned as `agentServiceFee` / `agentIssuedFee` and included in `agentSellingFare`
- `platformFee` (number, optional) - Platform fee in percent (e.g. 2 = 2%). Returned as the fraction `platformFee` (0.02) and the amount `platformFeeAmount`, which is included in `TOPSellingFare`
- `discountCBD` (number, optional) - CBD discount in percent. Returned as the fraction `discountCBD` and the amount `discountCBDAmount` (informational, not subtracted from `TOPSellingFare`)

#### `FlightPricingPolicy` (object)

Optional flight markup for specific airlines (`profile` only). For flights whose marketing carrier is listed in `airline`, it replaces `policy.markupPercent`; `policy.platformFee` and `policy.discountCBD` still apply and must be given.

- `type` ("FIXED" | "PERCENT", required) - "FIXED": `amount` per passenger. "PERCENT": `percent` of the published fare
- `amount` (number, optional) - Agent fee per passenger when `type` is "FIXED"
- `percent` (number, optional) - Agent markup in percent when `type` is "PERCENT"
- `airline` (object, required) - Object whose values are lists of marketing carrier codes this policy applies to (the keys are not interpreted), e.g. `{"domestic": ["GA", "QG"]}`

### Flight Types

#### `ScheduleInfo` (object)

- `journeys` (Journey[], required)
- `segments` (Segment[], required)
- `legs` (Leg[], required)

#### `ScheduleResult` (object)

- `journeyType` (JourneyType, required)
- `journeyIDS` (JourneyID[], required)
- `segmentIDS` (SegmentID[], required)
- `currencyCode` (string, optional)
- `journeySegmentFares` (JourneySegmentFare[], required)

#### `ScheduleFareInfoParams` (object)

- `totalPaxs` (PaxCount, required)

#### `ScheduleFareInfo` (object)

- `totalPaxs` (PaxCount, required)
- `segments` (SegmentResult[], required)
- `journeys` (BookingJourney[], optional)

#### `ScheduleFareDetails` (object)

- `journeyIDS` (JourneyID[], required)
- `segmentIDS` (SegmentID[], required)
- `agentCode` (AgentCode, required)
- `journeySegmentFares` (JourneySegmentFareSelection[], required)
- `isCombinedJourneys` (boolean, required)

#### `JourneySegmentFareSelection` (object)

Used in schedule fare request

- `journeyID` (JourneyID, required)
- `segmentFares` (SegmentFareSelection[], required)

#### `ScheduleFareDetailResult` (object)

- `journeyIDS` (JourneyID[], required)
- `segmentIDS` (SegmentID[], required)
- `agentCode` (AgentCode, required)
- `supplairCode` (SupplairCode, required)
- `fareDetails` (FareDetail[], required)
- `fareSummary` (FareSummary, required)
- `segmentSSRS` (FareSegmentSSR[], optional)

#### `FlightBookInfo` (object)

- `contactInfo` (ContactInfo, required)
- `paxs` (Pax[], required)
