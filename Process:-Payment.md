Authors: Alanna Ivey
---

## Overview

RhytmiQ allows customers to search for and request songs at a participating venue. **Standard song requests do not require payment.** Customers who have created an account can optionally purchase a **Priority Boost** for one of their approved song requests.

The payment flow is being developed using **Stripe Checkout**, which provides a hosted payment page. RhytmiQ's Django backend creates a Checkout session and records a pending payment in PostgreSQL. Stripe sends an event to the application's webhook when checkout completes. The backend is designed to verify that event before updating the payment record.

> **Prototype note:** The test checkout has successfully opened in Stripe Sandbox, and RhytmiQ has stored a `PENDING` payment record. Automatic confirmation as `COMPLETED` has **not yet been verified end-to-end**, and paying does **not yet change a song's queue priority**. The walkthrough below describes the intended experience and identifies current prototype limitations.

## Process at a Glance

```mermaid
flowchart TD
    A[Customer selects a venue and song] --> B[Submit standard song request]
    B --> C{Approved by staff?}
    C -- No --> D[Wait for review or show rejection]
    C -- Yes --> E{Registered customer?}
    E -- No --> F[Log in or create account for paid priority]
    E -- Yes --> G[Choose Priority Boost]
    F --> G
    G --> H[Stripe Checkout in Sandbox]
    H --> I{Payment succeeds?}
    I -- No / cancelled --> J[No priority boost]
    I -- Yes --> K[Stripe sends signed webhook]
    K --> L[Django verifies payment and updates record]
    L --> M[Apply queue boost — planned]
```

---

## Requirements Before Purchasing Priority

- The customer must be **signed in to a RhytmiQ account**.
- The song request must belong to that customer and the selected venue.
- Staff must have **approved** the request, and the request must be in the venue's queue.
- The venue's song restrictions and staff approval are **not bypassed** by payment.

Guests can still submit ordinary song requests without purchasing priority.

---

## Step-by-Step Payment Walkthrough

### Step 1 — Log in or create an account

Visit RhytmiQ and select **Log In** or **Register**. A registered account is required to buy priority because the payment must be associated with a specific customer and song request.

*Screenshot to add: RhytmiQ login or registration screen.*

### Step 2 — Find and request a song

Select the appropriate venue, search for a song by title or artist, and submit a standard request. RhytmiQ searches its local catalog and can retrieve additional song information through MusicBrainz.

The song request is evaluated against venue restrictions and staff review rules. Only approved requests can enter the queue and become eligible for the current priority checkout prototype.

*Screenshot to add: Song search results and the song request interface.*

### Step 3 — Select an approved request for Priority Boost

After staff approval, the customer can select an approved, queued request for a Priority Boost.

**Current prototype:** This action is available on a separate **Priority Payment Demo** page rather than the regular Customer Dashboard. The demonstration page lists eligible requests and displays a **Test $1.00 Priority Checkout** button. The price is a configurable **test value**, not a confirmed production price.

*Screenshot to add: Priority Payment Demo showing an approved song and the purple checkout button.*

### Step 4 — Complete Stripe Checkout

When the customer selects the checkout button, Django creates a pending payment record and a Stripe Checkout session. The browser then opens Stripe's hosted checkout page.

In the **Stripe Sandbox** environment, the customer can complete checkout using Stripe-provided test payment details. No real money is transferred during this demonstration. RhytmiQ does not collect or store the card number in its Django database.

*Screenshot to add: Stripe Checkout with the visible “Sandbox” label and Priority Boost amount. Hide or crop all entered personal/payment details.*

### Step 5 — Confirm the payment status

After checkout, Stripe is expected to send a `checkout.session.completed` event to RhytmiQ's webhook. The webhook verifies Stripe's signature and matches the Checkout session and amount to the pending payment record.

**Intended result:** The payment changes from `PENDING` to `COMPLETED` in PostgreSQL. **Current verification status:** Checkout was demonstrated successfully, but the last observed payment record remained `PENDING`; webhook delivery or processing still needs to be resolved.

*Screenshot to add once fixed: successful Stripe test event alongside the corresponding `COMPLETED` payment record (with secrets hidden).*

### Step 6 — Receive priority in the queue (planned)

After payment verification is reliable, RhytmiQ will connect a completed Priority Boost to the approved song's queue entry. The boost must respect venue rules and staff management. **Queue priority changes are not yet implemented as part of the tested payment flow.**

---

## Payment Architecture

| Component | Responsibility |
| --- | --- |
| `core/payment_views.py` | Contains the Checkout creation and Stripe webhook handlers. |
| `core/urls.py` | Exposes the venue-specific checkout route and webhook endpoint. |
| `Payments` model | Stores amount, status, customer/request relationship, and Stripe transaction identifiers. |
| `SongRequest` and `Queue` models | Establish ownership, approval, and queue eligibility. |
| PostgreSQL | Stores RhytmiQ payment records. |
| Stripe Checkout | Hosts the payment form and processes sandbox transactions. |
| Stripe CLI | Forwards test webhook events to the local Django server during development. |

**Key backend routes:**

- `POST /venues/<venue_slug>/requests/<request_id>/priority-checkout/` — initiate checkout for an eligible request.
- `POST /payments/stripe/webhook/` — receive signed payment events from Stripe.
- `GET /venues/<venue_slug>/priority-demo/` — prototype testing interface, **not** the final customer dashboard integration.

**Security controls in the current code:** Login is required to initiate checkout; the selected request must belong to the authenticated user and be approved and queued; the webhook is designed to validate Stripe's signature and match session identifiers, currency, and amount. Credentials belong in local environment settings, not in GitHub source files.

---

## Implementation and Testing Status

| Feature | Status | Evidence / next action |
| --- | --- | --- |
| Stripe Python SDK integrated with Docker | Implemented | The application imports Stripe successfully. |
| Checkout session creation | Demonstrated | Test checkout opened in Stripe Sandbox. |
| Payment record creation | Demonstrated | A `$1.00` payment record was created with status `PENDING`. |
| Signed webhook handler | Implemented in code | Investigate delivery/processing and validate with tests. |
| Update payment to `COMPLETED` | **Not yet verified** | End-to-end payment still showed `PENDING`. |
| Priority Boost in Customer Dashboard | Planned | Currently accessible through a demonstration page. |
| Apply paid boost to live queue | Planned | Must occur only after verified payment. |
| Failed/cancelled payment and refund testing | To be completed | Add automated scenarios and confirm status behavior. |

*These statuses describe the previously demonstrated prototype. Update them after the next verified test run or code review.*

## Handling Unsuccessful Payments

| Situation | Expected behavior |
| --- | --- |
| Customer is not signed in | Require login before purchasing priority. |
| Song is unapproved or not queued | Reject the checkout request. |
| Customer cancels Checkout | No paid boost should be granted. |
| Checkout fails or payment is unpaid | Do not mark the payment completed or boost the queue. |
| Webhook arrives more than once | Handle repeated delivery safely without applying duplicate boosts. |
| Payment succeeds but webhook confirmation is missing | Leave completion unconfirmed and investigate; do not manually assume payment succeeded. |

---

## Related RhytmiQ Wiki Pages

- [Processes](https://github.com/jametel/f26-team-blue/wiki/Processes)
- [Process: Searching for Songs](https://github.com/jametel/f26-team-blue/wiki/Process:-Searching-for-Songs)
- [Process: Account Creation and Onboarding](https://github.com/jametel/f26-team-blue/wiki/Process:-Account-Creation-and-Onboarding)
- [Interface: Song Search](https://github.com/jametel/f26-team-blue/wiki/Interface:-Song-Search)