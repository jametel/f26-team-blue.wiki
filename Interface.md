Authors: Alanna Ivey
---

# Interface Overview

**Page purpose:** Provide a directory of RhytmiQ's primary screens and explain how customers, staff, and owners navigate between them.

---

## Overview

RhytmiQ is a web application with role-aware pages. Visitors can explore music without installing additional software; venue staff and owners access additional controls after authentication. This documentation covers the interfaces present in the reviewed development prototype.

## Application Interfaces

| Page | Intended users | Main purpose |
| --- | --- | --- |
| [Home Page](https://github.com/jametel/f26-team-blue/wiki/Interface:-Home-Page) | Everyone | Introduces the product and provides navigation and venue selection. |
| [Login Page](https://github.com/jametel/f26-team-blue/wiki/Interface:-Login-page) | Registered users | Authenticates accounts and links to registration. |
| [Song Search](https://github.com/jametel/f26-team-blue/wiki/Interface:-Song-Search) | Guests and registered users | Finds songs and submits venue-specific requests. |
| [Staff Dashboard](https://github.com/jametel/f26-team-blue/wiki/Interface:-Staff-Dashboard) | Authorized venue staff | Reviews requests and manages queue entries. |
| [Owner Dashboard](https://github.com/jametel/f26-team-blue/wiki/Interface:-Owner-Dashboard) | Venue owner | Views request statistics and manages venue team access. |
| Customer Dashboard (not yet a separate wiki page) | Customers | Displays previously submitted requests and their status. |



## Navigation and Access

Customers typically reach a venue's song-search page from its QR code or by selecting a venue on the Home Page. A successful request redirects to **My Requests**, where statuses can be reviewed. Staff and owners log in, select an accessible venue, and use their respective dashboards.

Role restrictions are enforced by the Django backend, not merely by hiding navigation elements. Access to staff actions depends on the user's role and association with the current venue; owner-only functions require venue ownership or appropriate superuser authorization.

## Common Design Elements

- **Shared navigation:** Home, music search, authentication, and role-appropriate dashboard links.
- **Venue context:** The selected venue determines which requests and queue entries are displayed.
- **Forms and buttons:** Used to search songs, request songs, update statuses, and change queue order.
- **Status and feedback messages:** Inform users when actions succeed, are rejected, or require attention.


---

[Home](https://github.com/jametel/f26-team-blue/wiki/Home) | [Processes](https://github.com/jametel/f26-team-blue/wiki/Processes)
