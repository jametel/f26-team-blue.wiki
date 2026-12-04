**Authors**: Lucas Hayes, Alanna Ivey 

## Description
The Staff Dashboard allows authorized venue personnel to review customer song requests and manage the approved music queue. It supports staff moderation while preserving venue-specific control over incoming requests and their order.

## Layout and Components

| Component | Description |
| --- | --- |
| **Venue QR link** | Shows the QR page used to direct visitors to the selected venue. |
| **Song Requests section** | Lists incoming requests and their current statuses. |
| **Request action buttons** | Let staff approve or reject pending requests and mark approved requests as played or otherwise manage them, where supported. |
| **Request availability controls** | Allow authorized staff to pause or resume incoming requests for the venue. |
| **Approved Queue section** | Lists queue entries ordered by higher priority first, then queue position. |
| **Move Up / Move Down** | Reorders entries within the same priority group. |
| **Set Priority** | Changes an entry's manually assigned priority within the allowed range. |
| **Remove** | Removes an approved entry through the queue-management workflow. |

## Workflow: Review Incoming Requests

1. Log in as an authorized staff member or owner.
2. Open the **Staff Dashboard** and find **Song Requests**.
3. Review each pending song and any available eligibility decision information.
4. Approve or reject the request using the provided action.
5. If approved, the request enters the venue's queue; rejected requests should not be queued.

## Workflow: Manage the Approved Queue

1. Scroll to **Approved Queue**.
2. Review the title, artist, and queue priority for each entry.
3. Use **Move Up** or **Move Down** to adjust its position among entries of the same priority.
4. Use **Set Priority** if a permitted manual priority adjustment is necessary.
5. Mark songs played or remove entries through their provided controls after the appropriate staff decision.

## Expected Behavior and Restrictions

- Only authorized users associated with the venue can take staff actions.
- New requests can be paused without deleting existing requests.
- Queue order considers priority before position.
- Invalid status changes, including attempting to approve a rejected request through an unsupported transition, are blocked by backend rules.
- Manual staff priority controls are **not equivalent to a verified paid Priority Boost**; the payment-to-queue connection remains separate work.

## Implementation Status

**Present in reviewed prototype:** requests list, status updates, approved queue, move up/down, manual priority updates, remove action, and request availability control.  
**Still to test or develop:** automatic live updates across browsers, full staff-action auditing, and priority changes driven by successful paid checkout.

---

[Interface Overview](https://github.com/jametel/f26-team-blue/wiki/Interface) | [Owner Dashboard](https://github.com/jametel/f26-team-blue/wiki/Interface:-Owner-Dashboard) | [Searching for Songs](https://github.com/jametel/f26-team-blue/wiki/Process:-Searching-for-Songs)
