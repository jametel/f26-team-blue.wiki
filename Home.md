**Authors:** Bea Eggleston, Andrew Behre, Alanna Ivey

---

## Welcome to RhytmiQ!

At small cafes, coffee shops, local restaurants, and other places in the hospitality industry, the atmosphere of a venue directly impacts customer satisfaction and dwell time. Solutions exist in the form of customer-interactive music management tools, but most come with limitations and compromises. RhythmiQ is a cheap solution that runs on the web and requires no additional hardware. This demo leverages external API tools to allow for more efficiency and more effective demonstrations of the concept.

## Who Uses RhytmiQ?

| Role | Main actions |
| --- | --- |
| Guest | Open a venue's QR link, search for songs, submit free requests, and track request status. |
| Registered customer | Access customer features and, as planned, purchase priority for eligible approved requests. |
| Staff | Review requests, approve or reject songs, manage the queue, and pause incoming requests. |
| Owner | Monitor venue activity, oversee staff roles, access QR codes, and manage supported venue settings. |

## Core Features
### Song Search and Requests
Customers can search by song title or artist. RhytmiQ first searches its locally stored songs and can obtain additional recording metadata from **MusicBrainz**. Requests are associated with the selected venue and evaluated against available venue restrictions.

### Venue Management
Venue-specific controls help staff and owners manage the atmosphere. The prototype has request availability controls, request status tracking, an approved queue, and song-eligibility evaluation using the Vibe Engine services.

### Priority Payments — In Development
Stripe Checkout opened successfully in a test/sandbox demo, and PostgreSQL stored a pending payment. **Verified payment completion and automatic paid queue priority were not yet demonstrated in the reviewed prototype.** Standard song requests do not require payment.

## Explore the Documentation

| Section | Contents |
| --- | --- |
| [Interface Overview](https://github.com/jametel/f26-team-blue/wiki/Interface) | Screens and their major components. |
| [Processes](https://github.com/jametel/f26-team-blue/wiki/Processes) | Steps for registration, song requests, staff login, and payment. |
| [Glossary & Definitions](https://github.com/jametel/f26-team-blue/wiki/Glossary-%26-Definitions) | Key project terminology. |
| [Tasks](https://github.com/jametel/f26-team-blue/wiki/Tasks) | Short instructions for common user tasks. |
| [References](https://github.com/jametel/f26-team-blue/wiki/References) | Supporting studies and external documentation. |

## Current Technology

- **Django / Python:** web application and business logic.
- **PostgreSQL:** venues, users, songs, requests, queues, and payment records.
- **MusicBrainz:** recording metadata lookup when local search has no match.
- **Stripe Checkout (test environment):** development integration for Priority Boost payments.
- **Docker Compose:** local application and database environment.

## Development Scope

RhytmiQ is an evolving prototype. Search, guest requests, staff queue actions, and role-aware dashboards have code in the reviewed version. Payment processing, automated queue boosts, and production deployment require additional integration and verification. Documentation should distinguish **implemented behavior** from **planned behavior** as the project changes.

---

[View the Source Repository](https://github.com/jametel/f26-team-blue) | [Processes](https://github.com/jametel/f26-team-blue/wiki/Processes) | [Interfaces](https://github.com/jametel/f26-team-blue/wiki/Interface)
