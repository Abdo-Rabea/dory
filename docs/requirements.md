# Dory: Software Requirements Specification

|                            |                                           |
| -------------------------- | ----------------------------------------- |
| **Project**                | Dory, a virtual queue reservation system  |
| **Document**               | Software Requirements Specification (SRS) |
| **Version**                | 0.1 (Draft)                               |
| **Date**                   | 5 December 2026                           |
| **Status**                 | Draft for review                          |
| **Location in repository** | `docs/requirements.md`                    |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Glossary](#2-glossary)
3. [Product Overview](#3-product-overview)
4. [Business Rules](#4-business-rules)
5. [Functional Requirements](#5-functional-requirements)
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [External Interfaces](#7-external-interfaces)
8. [Out of Scope and Future Work](#8-out-of-scope-and-future-work)
9. [Open Issues](#9-open-issues)
10. [Traceability](#10-traceability)
11. [Revision History](#11-revision-history)

---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements for Dory, a web application that lets customers join a service queue remotely instead of waiting physically at a clinic, restaurant, or similar business. It defines what the system shall do and the rules it shall follow. It does not describe how the system is built; design decisions are recorded separately in `docs/design/`.

### 1.2 Scope

Dory consists of two user-facing web interfaces and a supporting backend:

- A **customer interface** for joining a queue, tracking position and estimated wait, and checking in on arrival.
- A **staff interface** for managing a queue: calling customers, serving them, adding walk-ins, and resolving customers who did not arrive.
- A **server** that holds the queue state, enforces the rules in this document, runs timers, and delivers real-time updates.

The source code is organised in the repository as `client/` (web interfaces) and `server/` (API and background worker).

This document covers release v1. Items deferred to later releases are listed in Section 8.

### 1.3 Intended Audience

- The project owner and developer, who use it to guide implementation and testing.
- Reviewers and future contributors, who use it to understand intended behaviour.

### 1.4 Document Conventions

**Requirement identifiers.** Each requirement has a unique identifier of the form `PREFIX-GROUP-NN`, for example `FR-JOIN-03`. Identifiers are never reused. If a requirement is withdrawn it is marked as withdrawn, not renumbered.

| Prefix | Meaning                    |
| ------ | -------------------------- |
| BR     | Business rule              |
| FR     | Functional requirement     |
| NFR    | Non-functional requirement |
| TR     | Status transition          |
| OI     | Open issue                 |
| A      | Assumption                 |

**Requirement language.** The word "shall" denotes a mandatory behaviour. "Should" denotes a recommended behaviour that may be omitted with justification. "May" denotes an optional behaviour.

**Priority (MoSCoW).** Every requirement within v1 carries one of the following priorities:

| Priority | Meaning                                            |
| -------- | -------------------------------------------------- |
| Must     | Required for v1 to be considered complete.         |
| Should   | Important; included in v1 unless time prevents it. |
| Could    | Desirable; included only if time allows.           |

Requirements that are not planned for v1 are listed in Section 8 as "Won't (this release)".

### 1.5 Related Documents

The following documents are planned and will be linked here as they are created.

| Document                              | Location                                    |
| ------------------------------------- | ------------------------------------------- |
| User stories with acceptance criteria | [`docs/user-stories.md`](./user-stories.md) |
| Architecture                          | `docs/design/architecture.md`               |
| Sequence diagrams                     | `docs/design/sequences.md`                  |
| Data model                            | `docs/design/data-model.md`                 |
| Edge-case analysis                    | `docs/design/edge-cases.md`                 |
| User interface wireframes             | `docs/ui/`                                  |
| API contract                          | `docs/api/openapi.yaml`                     |

---

## 2. Glossary

| Term                 | Definition                                                                                    |
| -------------------- | --------------------------------------------------------------------------------------------- |
| Business             | An organisation that offers a service and runs a queue, such as a clinic or restaurant.       |
| Queue                | An ordered list of tickets for one business. In v1 each business has exactly one queue.       |
| Ticket               | A customer's place in a queue. It has a status and a queue key.                               |
| Customer             | A person who joins a queue to receive a service. In v1 customers are guests without accounts. |
| Staff                | A person who manages a queue on behalf of the business.                                       |
| Remote ticket        | A ticket created by a customer through the customer interface.                                |
| Walk-in              | A customer who is physically present and is added to the queue by staff.                      |
| Queue key            | A timestamp that determines a ticket's position. Tickets are ordered by ascending queue key.  |
| Call                 | The act of notifying a waiting customer to travel to the business.                            |
| Grace period         | The time a called customer has to arrive before being treated as not arrived.                 |
| Check-in             | A customer's confirmation of arrival, made by scanning the business QR code.                  |
| Not-arrived          | The status of a called ticket whose grace period ended without check-in.                      |
| Expiry period        | The time a not-arrived ticket remains open for staff action before it expires.                |
| Average service time | The business-configured number of minutes one service is expected to take.                    |
| Travel time          | The number of minutes a customer says they need to reach the business.                        |
| Guest session        | A server-side record that links a browser to a customer without a username or password.       |
| Terminal status      | A status from which a ticket can never change: served, cancelled, deleted, or expired.        |
| Active ticket        | A ticket whose status is not terminal.                                                        |

---

## 3. Product Overview

### 3.1 Problem Statement

Customers of clinics, restaurants, and similar services typically wait on site for an unknown time. This wastes the customer's time, crowds the premises, and gives the business no control over arrival timing.

Dory replaces the physical waiting line with a virtual one. Customers join from their phones, wait wherever they choose, and are asked to come when their turn approaches.

### 3.2 Product Perspective

```mermaid
flowchart TB
  subgraph today["Today: physical queue"]
    direction LR
    A1["Travel to the venue"] --> A2["Wait on site, duration unknown"] --> A3["Get served"]
  end
  subgraph dory["With Dory: virtual queue"]
    direction LR
    B1["Join from phone"] --> B2["Wait anywhere"] --> B3["Get notified"] --> B4["Arrive and check in"] --> B5["Get served"]
  end
  today ~~~ dory
```

### 3.3 User Roles

| Role     | Description                                                                                                       | Authentication             |
| -------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------- |
| Customer | A guest who joins a queue to receive a service. Identified by name and phone number.                              | Guest session (no account) |
| Staff    | An employee or owner of the business who manages the queue. Also configures the queue and registers the business. | Email and password         |

There is no separate administrator role in v1. A staff member belongs to exactly one business.

### 3.4 Operating Environment

- Customers use a modern mobile or desktop web browser with internet access.
- Staff use a web browser on a tablet, phone, or computer with internet access.
- The server runs as containers and can be started with a single command (see `NFR-DEP-01`).

### 3.5 Assumptions and Constraints

| ID   | Statement                                                                                      |
| ---- | ---------------------------------------------------------------------------------------------- |
| A-01 | Customers have a smartphone with a web browser and mobile data when waiting remotely.          |
| A-02 | At least one staff member is available at the business during queue hours.                     |
| A-03 | Each business operates at a single physical location in a single time zone.                    |
| A-04 | Phone numbers are not verified in v1; they are used as an identifier only.                     |
| A-05 | Staff members are trusted users of their own business.                                         |
| A-06 | A queue serves one ticket at a time (see `OI-01`).                                             |
| A-07 | The system is developed and maintained by one person; the specification is intentionally lean. |

### 3.6 Release Scope

**Included in v1:** customer join and live tracking, guest sessions, staff authentication, single queue per business, call next, serve next, walk-ins, not-arrived handling with excuse and expiry, wait estimate as a range, travel-time alert, undo of the last staff action, real-time updates, browser notifications, audit log, queue configuration, QR check-in.

**Deferred:** see Section 8.

---

## 4. Business Rules

Business rules are policies the system enforces. Functional requirements in Section 5 implement them.

### 4.1 Rules

| ID    | Rule                                                                                                                                                                                                                                                                                                      |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| BR-01 | In v1 each business has exactly one queue. The data model shall not prevent several queues per business in a later release.                                                                                                                                                                               |
| BR-02 | Tickets are ordered by ascending queue key. The queue key of a ticket is set to its creation time and changes only through the "Add to end" action (BR-07).                                                                                                                                               |
| BR-03 | Staff shall not reorder the queue. The only operations that affect a ticket's place are those defined in this document.                                                                                                                                                                                   |
| BR-04 | "Call next" notifies the waiting remote ticket with the lowest queue key. "Serve next" starts service for the arrived ticket with the lowest queue key, whether it is a walk-in or a remote ticket. These are separate actions.                                                                           |
| BR-05 | A called customer has a grace period to arrive. The default is 10 minutes and it is configurable per queue.                                                                                                                                                                                               |
| BR-06 | A called ticket whose grace period ends without check-in becomes not-arrived. A not-arrived customer may submit an excuse and an estimated arrival time. These are informational only; the system takes no automatic action based on them.                                                                |
| BR-07 | For a not-arrived ticket, staff may choose one of the following: "Serve now" (the ticket goes directly into service), "Add to end" (the ticket becomes arrived with a new queue key equal to the current time), "Penalty", or "Delete".                                                                   |
| BR-08 | A not-arrived ticket expires after the expiry period, measured from the moment it became not-arrived. The default is 120 minutes and it is configurable per queue. After expiry, staff can no longer act on the ticket and the customer must join the queue again.                                        |
| BR-09 | A penalty increments a counter on the customer record. The counter is used for analysis only and has no automatic consequence in v1. A penalty can be applied at most once per ticket.                                                                                                                    |
| BR-10 | A customer may hold at most one active ticket in a queue. Customers are identified by phone number for this purpose.                                                                                                                                                                                      |
| BR-11 | A walk-in ticket is created directly with the status arrived, with the source "walk-in", and a queue key equal to its creation time.                                                                                                                                                                      |
| BR-12 | For walk-ins, staff may mark the ticket as arrived or delete it. They shall not change its order.                                                                                                                                                                                                         |
| BR-13 | The estimated wait for a ticket is the number of tickets ahead of it multiplied by the queue's average service time. A ticket is "ahead" if it has a lower queue key and its status is waiting, called, not-arrived, arrived, or in-service. Tickets with terminal statuses are not counted.              |
| BR-14 | The estimated wait is shown to customers as a range of minus 20 percent to plus 20 percent of the estimate, each bound rounded to the nearest 5 minutes. For example, an estimate of 36 minutes is shown as "30 to 45 minutes". When no ticket is ahead, the customer is told that they are next instead. |
| BR-15 | A queue has one of three states: open, paused, or closed. A paused queue accepts no new tickets but continues serving existing ones. A closed queue accepts no new tickets and expires tickets that have not yet arrived (see `FR-QUEUE-05`).                                                             |
| BR-16 | A queue has at most one ticket in service at any time.                                                                                                                                                                                                                                                    |
| BR-17 | A staff member may undo the most recent staff action within 10 seconds, provided no later event has affected the same ticket.                                                                                                                                                                             |
| BR-18 | Every change to a ticket's status shall be recorded in an append-only event log.                                                                                                                                                                                                                          |

### 4.2 Ticket Statuses

| Status      | Meaning                                                 | Terminal | What the customer sees                                                                 |
| ----------- | ------------------------------------------------------- | -------- | -------------------------------------------------------------------------------------- |
| waiting     | Joined remotely, not yet called.                        | No       | Position, estimated wait range, and a button to leave the queue.                       |
| called      | Asked to come; grace period running.                    | No       | "Head over now", countdown, check-in button, and options to cancel or report lateness. |
| not-arrived | Grace period ended without check-in.                    | No       | Removal notice and a form for an excuse and estimated arrival.                         |
| arrived     | Checked in or added as a walk-in; waiting to be served. | No       | "You are checked in. Please wait to be served."                                        |
| in-service  | Being served.                                           | No       | "You are being served now."                                                            |
| served      | Service completed.                                      | Yes      | Thank-you message and an option to join again.                                         |
| cancelled   | The customer left the queue.                            | Yes      | Confirmation and an option to join again.                                              |
| deleted     | Removed by staff.                                       | Yes      | Notice of removal and an option to join again.                                         |
| expired     | Closed automatically by the system.                     | Yes      | Notice of expiry and an option to join again.                                          |

### 4.3 Ticket Lifecycle

```mermaid
stateDiagram-v2
  [*] --> waiting: remote join
  [*] --> arrived: walk-in added
  waiting --> called: Call next
  waiting --> cancelled: customer leaves
  waiting --> deleted: staff deletes
  waiting --> expired: queue closed
  called --> arrived: check-in or staff marks arrived
  called --> cancelled: customer cancels
  called --> deleted: staff deletes
  called --> not_arrived: grace period ends
  called --> expired: queue closed
  not_arrived --> in_service: Serve now
  not_arrived --> arrived: Add to end
  not_arrived --> deleted: staff deletes
  not_arrived --> expired: expiry period ends or queue closed
  arrived --> in_service: Serve next
  arrived --> deleted: staff deletes
  in_service --> served: Mark served
  served --> [*]
  cancelled --> [*]
  deleted --> [*]
  expired --> [*]
```

The identifiers `not_arrived` and `in_service` in the diagram correspond to the statuses "not-arrived" and "in-service" in the text.

### 4.4 Permitted Transitions

Any transition not listed below is forbidden and shall be rejected by the system.

| ID    | From                                  | To              | Trigger             | Actor    | Condition                                                                           |
| ----- | ------------------------------------- | --------------- | ------------------- | -------- | ----------------------------------------------------------------------------------- |
| TR-01 | (none)                                | waiting         | Customer joins      | Customer | Queue is open; customer has no active ticket in the queue.                          |
| TR-02 | (none)                                | arrived         | Walk-in added       | Staff    | Queue is open or paused.                                                            |
| TR-03 | waiting                               | called          | Call next           | Staff    | The ticket has the lowest queue key among waiting tickets.                          |
| TR-04 | waiting                               | cancelled       | Leave queue         | Customer | None.                                                                               |
| TR-05 | called                                | arrived         | Check-in by QR scan | Customer | Ticket is called.                                                                   |
| TR-06 | called                                | arrived         | Mark arrived        | Staff    | Ticket is called.                                                                   |
| TR-07 | called                                | cancelled       | Cancel ticket       | Customer | Ticket is called.                                                                   |
| TR-08 | called                                | not-arrived     | Grace period ends   | System   | Ticket is still called when the timer fires.                                        |
| TR-09 | not-arrived                           | in-service      | Serve now           | Staff    | No ticket is in service.                                                            |
| TR-10 | not-arrived                           | arrived         | Add to end          | Staff    | None. The queue key is set to the current time.                                     |
| TR-11 | not-arrived                           | expired         | Expiry period ends  | System   | Ticket is still not-arrived when the timer fires.                                   |
| TR-12 | arrived                               | in-service      | Serve next          | Staff    | The ticket has the lowest queue key among arrived tickets; no ticket is in service. |
| TR-13 | in-service                            | served          | Mark served         | Staff    | None.                                                                               |
| TR-14 | waiting, called, arrived, not-arrived | deleted         | Delete              | Staff    | None.                                                                               |
| TR-15 | waiting, called, not-arrived          | expired         | Queue closed        | System   | Queue is set to closed.                                                             |
| TR-16 | any non-terminal status               | previous status | Undo                | Staff    | Within 10 seconds of the staff action and no later event on the ticket.             |

---

## 5. Functional Requirements

### 5.1 Joining a Queue (FR-JOIN)

| ID         | Requirement                                                                                                                                             | Priority |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-JOIN-01 | The system shall provide a public join page for each queue, reachable through the business QR code or a link.                                           | Must     |
| FR-JOIN-02 | The join page shall show the business name, the queue state, the number of tickets ahead, and the estimated wait range.                                 | Must     |
| FR-JOIN-03 | The customer shall join by entering a name and a mobile phone number.                                                                                   | Must     |
| FR-JOIN-04 | The system shall validate the phone number format and the presence of the name, and shall show a clear error when validation fails.                     | Must     |
| FR-JOIN-05 | The customer shall be able to select a travel time from the values 5, 10, 15, 30, and 45 minutes. This field is optional.                               | Must     |
| FR-JOIN-06 | The system shall refuse a join request when the queue is paused or closed and shall explain why.                                                        | Must     |
| FR-JOIN-07 | If the customer already has an active ticket in the queue (BR-10), the system shall not create another and shall return the existing ticket.            | Must     |
| FR-JOIN-08 | The system shall assign each ticket a display number that is unique within the queue for the current business day.                                      | Should   |
| FR-JOIN-09 | After joining, the system shall show the ticket page, a prompt to save the personal ticket link, and an optional prompt to allow browser notifications. | Must     |

### 5.2 Guest Session (FR-SES)

| ID        | Requirement                                                                                                                                                                                    | Priority |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-SES-01 | When a customer joins, the system shall create a guest session identified by a random token of at least 256 bits. Only a hash of the token shall be stored.                                    | Must     |
| FR-SES-02 | The token shall be delivered to the browser in a cookie with the HttpOnly, Secure, and SameSite attributes.                                                                                    | Must     |
| FR-SES-03 | When the customer returns to the site, the client shall request the current session state; the system shall respond with the customer's active ticket, or with an indication that none exists. | Must     |
| FR-SES-04 | The system shall provide each ticket with a personal link that contains a separate secret token. Opening the link shall restore the session in any browser.                                    | Must     |
| FR-SES-05 | The ticket page shall offer a control to copy the personal link.                                                                                                                               | Must     |
| FR-SES-06 | A guest session shall remain valid while the customer has an active ticket and for 24 hours after the ticket reaches a terminal status.                                                        | Should   |
| FR-SES-07 | The system shall not allow a customer to recover a ticket by phone number alone.                                                                                                               | Must     |

### 5.3 Customer Ticket Experience (FR-TKT)

| ID        | Requirement                                                                                                                                                                                   | Priority |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-TKT-01 | The ticket page shall display content appropriate to the ticket's status, as listed in Section 4.2.                                                                                           | Must     |
| FR-TKT-02 | The ticket page shall update position, estimated wait, and status without a manual reload.                                                                                                    | Must     |
| FR-TKT-03 | A customer with a waiting ticket shall be able to leave the queue (TR-04).                                                                                                                    | Must     |
| FR-TKT-04 | For a called ticket, the page shall show a countdown to the arrival deadline. The countdown shall be derived from a deadline provided by the server and shall not depend on the device clock. | Must     |
| FR-TKT-05 | A customer with a called ticket shall be able to check in by scanning the business QR code (TR-05). The system shall accept a check-in only for a called ticket.                              | Must     |
| FR-TKT-06 | A customer with a called ticket shall have an option "I can't make it" that offers two choices: cancel the ticket (TR-07), or report that they will be late.                                  | Must     |
| FR-TKT-07 | A customer with a called or not-arrived ticket shall be able to submit an excuse of up to 200 characters and an estimated arrival time selected from 15, 30, and 45 minutes.                  | Must     |
| FR-TKT-08 | Submitting an excuse shall not change the ticket's status or the grace period.                                                                                                                | Must     |
| FR-TKT-09 | When a ticket reaches a terminal status, the page shall explain what happened and offer a way to join again.                                                                                  | Must     |

### 5.4 Staff Authentication and Business Setup (FR-AUTH)

| ID         | Requirement                                                                                                               | Priority |
| ---------- | ------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-AUTH-01 | A staff member shall be able to register with an email address and a password, and to provide the business name and type. | Must     |
| FR-AUTH-02 | Registration shall create the business and its single queue.                                                              | Must     |
| FR-AUTH-03 | A staff member shall be able to log in and log out.                                                                       | Must     |
| FR-AUTH-04 | A staff member shall only be able to view and manage the queue of their own business.                                     | Must     |
| FR-AUTH-05 | The owner of a business should be able to add further staff accounts for the same business.                               | Could    |

### 5.5 Queue Configuration (FR-QUEUE)

| ID          | Requirement                                                                                                                                                                                                                                                                                                      | Priority |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-QUEUE-01 | Staff shall be able to set the queue name, the average service time in minutes, the grace period in minutes, and the expiry period in minutes.                                                                                                                                                                   | Must     |
| FR-QUEUE-02 | The system shall enforce the following ranges: average service time 1 to 240 minutes, grace period 1 to 60 minutes, expiry period 15 to 1440 minutes.                                                                                                                                                            | Must     |
| FR-QUEUE-03 | Defaults shall be a grace period of 10 minutes and an expiry period of 120 minutes.                                                                                                                                                                                                                              | Must     |
| FR-QUEUE-04 | Staff shall be able to set the queue state to open, paused, or closed (BR-15).                                                                                                                                                                                                                                   | Must     |
| FR-QUEUE-05 | When staff close a queue, the system shall first show the number of tickets in each status and ask for confirmation. On confirmation, tickets that are arrived or in-service shall continue; tickets that are waiting, called, or not-arrived shall expire (TR-15) and the affected customers shall be notified. | Must     |
| FR-QUEUE-06 | The system shall generate one fixed QR code per queue that encodes the check-in address, and staff shall be able to download or print it.                                                                                                                                                                        | Must     |
| FR-QUEUE-07 | A change to the average service time shall take effect immediately for all wait estimates. A change to the grace period shall apply only to tickets called after the change.                                                                                                                                     | Must     |

### 5.6 Calling and Serving (FR-CALL)

| ID         | Requirement                                                                                                                                                                                                       | Priority |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-CALL-01 | The staff dashboard shall list all active tickets in queue-key order, showing number, name, status, source, and for waiting tickets the travel time and estimated wait.                                           | Must     |
| FR-CALL-02 | "Call next" shall select the waiting ticket with the lowest queue key, set its status to called, start its grace period, and notify the customer (TR-03).                                                         | Must     |
| FR-CALL-03 | "Call next" shall be rejected with a clear message when no ticket is waiting.                                                                                                                                     | Must     |
| FR-CALL-04 | Staff shall be able to mark a called ticket as arrived (TR-06).                                                                                                                                                   | Must     |
| FR-CALL-05 | "Serve next" shall select the arrived ticket with the lowest queue key and set it to in-service (TR-12).                                                                                                          | Must     |
| FR-CALL-06 | "Serve next" shall be rejected with a clear message when no ticket is arrived or when a ticket is already in service.                                                                                             | Must     |
| FR-CALL-07 | Staff shall be able to mark the ticket in service as served (TR-13).                                                                                                                                              | Must     |
| FR-CALL-08 | Staff shall be able to delete a ticket that is waiting, called, arrived, or not-arrived (TR-14). A reason may be entered.                                                                                         | Must     |
| FR-CALL-09 | The dashboard shall show a "now serving" area with the current ticket and the elapsed service time.                                                                                                               | Must     |
| FR-CALL-10 | The dashboard should show a warning when a ticket has been in service for longer than three times the average service time.                                                                                       | Should   |
| FR-CALL-11 | The system shall provide no operation that reorders tickets other than those defined in BR-07 (BR-03).                                                                                                            | Must     |
| FR-CALL-12 | Each staff action shall be processed atomically. Two simultaneous "Call next" requests shall never select the same ticket.                                                                                        | Must     |
| FR-CALL-13 | Each staff action shall state the status the staff member expected the ticket to have. If the actual status differs, the system shall reject the action with a conflict response and the dashboard shall refresh. | Must     |
| FR-CALL-14 | Each staff action shall carry a unique request identifier so that a repeated request has no additional effect.                                                                                                    | Must     |

### 5.7 Walk-ins (FR-WALK)

| ID         | Requirement                                                                                                                                                                          | Priority |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| FR-WALK-01 | Staff shall be able to add a walk-in by entering a name and, optionally, a phone number.                                                                                             | Must     |
| FR-WALK-02 | The walk-in ticket shall be created according to BR-11 (TR-02).                                                                                                                      | Must     |
| FR-WALK-03 | If the entered phone number matches an active remote ticket in the same queue, the system shall prompt staff to mark that ticket as arrived instead of creating a duplicate (BR-10). | Should   |
| FR-WALK-04 | Walk-in tickets shall not be called. They shall be subject to the actions allowed in BR-12 and shall be included in wait estimates (BR-13).                                          | Must     |

### 5.8 Not-Arrived Handling (FR-LATE)

| ID         | Requirement                                                                                                                                                                                                | Priority |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-LATE-01 | The system shall change a called ticket to not-arrived when its grace period ends, but only if the ticket is still called at that moment (TR-08).                                                          | Must     |
| FR-LATE-02 | When a ticket becomes not-arrived, the system shall notify the customer and offer the excuse form (FR-TKT-07).                                                                                             | Must     |
| FR-LATE-03 | The dashboard shall show not-arrived tickets in a separate list including the excuse, the estimated arrival, and the time remaining before expiry.                                                         | Must     |
| FR-LATE-04 | For a not-arrived ticket, staff shall be able to choose "Serve now" (TR-09), "Add to end" (TR-10), "Penalty", or "Delete" (TR-14).                                                                         | Must     |
| FR-LATE-05 | "Serve now" shall be rejected while another ticket is in service.                                                                                                                                          | Must     |
| FR-LATE-06 | "Penalty" shall increase the customer's no-show counter by one and mark the ticket as penalised. It shall not change the ticket's status and shall be rejected if the ticket is already penalised (BR-09). | Must     |
| FR-LATE-07 | The system shall expire a not-arrived ticket when its expiry period ends (TR-11). An expired ticket shall accept no further staff action.                                                                  | Must     |
| FR-LATE-08 | The system shall not take any automatic action based on the customer's excuse or estimated arrival (BR-06).                                                                                                | Must     |

### 5.9 Wait Estimate (FR-EST)

| ID        | Requirement                                                                                                                                                                                   | Priority |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-EST-01 | The system shall calculate the estimated wait at the time of each request and shall not store it.                                                                                             | Must     |
| FR-EST-02 | The estimate shall follow BR-13 and the display format shall follow BR-14.                                                                                                                    | Must     |
| FR-EST-03 | The displayed range should change only when it differs from the previously shown range by at least 5 minutes, to avoid visible flicker.                                                       | Should   |
| FR-EST-04 | When an action causes a customer's estimate to increase, such as "Serve now" placing another ticket ahead of them, the customer shall be shown a short message that the estimate was updated. | Should   |
| FR-EST-05 | The staff dashboard shall show the estimated wait for each waiting ticket.                                                                                                                    | Should   |

### 5.10 Travel-Time Alert (FR-TRV)

| ID        | Requirement                                                                                                                                                                                  | Priority |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-TRV-01 | For a ticket with a travel time, the system shall send a single "leave soon" alert when the lower bound of the estimated wait range is less than or equal to the travel time plus 5 minutes. | Should   |
| FR-TRV-02 | If this condition is already true when the customer joins, the system shall show "Leave now" instead of a separate alert.                                                                    | Should   |
| FR-TRV-03 | The system shall record when the alert was sent and shall not send it again for the same ticket.                                                                                             | Should   |
| FR-TRV-04 | The alert is advisory. It shall not change the ticket's status or position, and calling remains a staff action.                                                                              | Must     |

### 5.11 Notifications and Real-Time Updates (FR-NOT)

| ID        | Requirement                                                                                                                                                                                                                         | Priority |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-NOT-01 | The system shall push status changes to the customer and staff interfaces over a persistent real-time connection.                                                                                                                   | Must     |
| FR-NOT-02 | If the real-time connection is lost, the client shall reconnect automatically and reload the current state from the server.                                                                                                         | Must     |
| FR-NOT-03 | The client shall poll the server at an interval of 15 to 30 seconds while the real-time connection is unavailable.                                                                                                                  | Should   |
| FR-NOT-04 | When the customer has granted permission, the system shall send a browser notification for each of the following: the ticket was called, the ticket became not-arrived, the "leave soon" alert, and a correction following an undo. | Should   |
| FR-NOT-05 | The interface shall explain that permission is optional and that the page must remain open if permission is not granted.                                                                                                            | Should   |
| FR-NOT-06 | Real-time messages shall be treated as hints. The database shall be the sole source of truth, and the interface shall display the state returned by the server.                                                                     | Must     |

### 5.12 Undo (FR-UNDO)

| ID         | Requirement                                                                                                                      | Priority |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-UNDO-01 | After a staff action, the dashboard shall offer an "Undo" control for 10 seconds.                                                | Must     |
| FR-UNDO-02 | Undo shall apply to these actions: Call next, Serve next, Mark arrived, Mark served, Delete, Penalty, Serve now, and Add to end. | Must     |
| FR-UNDO-03 | Undo shall restore the ticket's previous status and previous queue key and shall reverse any counter change made by the action.  | Must     |
| FR-UNDO-04 | Undo shall be rejected if any later event has affected the same ticket.                                                          | Must     |
| FR-UNDO-05 | Undo shall not apply to automatic system events such as grace-period end or expiry.                                              | Must     |
| FR-UNDO-06 | The undo shall itself be recorded in the event log (BR-18).                                                                      | Must     |
| FR-UNDO-07 | If an undone action had already notified the customer, the system shall send a correction message stating the current state.     | Should   |

### 5.13 Background Processing (FR-WRK)

| ID        | Requirement                                                                                                                                                                                | Priority |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| FR-WRK-01 | Grace periods and expiry periods shall be processed by a background worker separate from request handling.                                                                                 | Must     |
| FR-WRK-02 | The worker shall not rely only on in-memory timers. It shall also periodically scan the database for tickets whose deadline has passed, so that a restart does not leave tickets stranded. | Must     |
| FR-WRK-03 | Worker actions shall be idempotent. Running the same action twice shall have the same effect as running it once.                                                                           | Must     |

### 5.14 Audit Log (FR-AUD)

| ID        | Requirement                                                                                                                                                                          | Priority |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| FR-AUD-01 | Every status change shall create an event record with the ticket, the previous and new status, the previous queue key, the actor type (customer, staff, or system), and a timestamp. | Must     |
| FR-AUD-02 | Event records shall be append-only. The application shall provide no way to modify or delete them.                                                                                   | Must     |
| FR-AUD-03 | Statistics shall be derived from the event log, not from the current ticket state.                                                                                                   | Should   |

---

## 6. Non-Functional Requirements

Capacity targets for v1: up to 50 queues, 500 concurrent customers, and 20 concurrent staff users on a single small server.

### 6.1 Performance (NFR-PERF)

| ID          | Requirement                                                                                              | Priority |
| ----------- | -------------------------------------------------------------------------------------------------------- | -------- |
| NFR-PERF-01 | Staff actions shall complete within 500 ms at the 95th percentile under the capacity targets.            | Must     |
| NFR-PERF-02 | A status change shall be visible to affected clients within 2 seconds at the 95th percentile.            | Must     |
| NFR-PERF-03 | The customer ticket page shall become usable within 3 seconds on a mid-range phone with a 4G connection. | Should   |

### 6.2 Reliability and Data Integrity (NFR-REL)

| ID         | Requirement                                                                                                                                          | Priority |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-REL-01 | Status transitions shall be atomic and shall use database transactions and conditional updates so that simultaneous requests cannot corrupt a queue. | Must     |
| NFR-REL-02 | The database shall enforce that a customer has at most one active ticket per queue and that status values are valid.                                 | Must     |
| NFR-REL-03 | No ticket shall be lost or left in an incorrect status because of a server or worker restart (FR-WRK-02).                                            | Must     |
| NFR-REL-04 | The system shall degrade gracefully when the real-time channel fails, by falling back to polling (FR-NOT-03).                                        | Should   |
| NFR-REL-05 | The database shall be backed up at least once per day.                                                                                               | Should   |
| NFR-REL-06 | The target availability is 99 percent per month, measured as best effort.                                                                            | Could    |
| NFR-REL-07 | All timestamps shall be stored in UTC and displayed in the business's time zone.                                                                     | Must     |

### 6.3 Security (NFR-SEC)

| ID         | Requirement                                                                                                                                                                              | Priority |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-SEC-01 | Staff passwords shall be stored using a modern adaptive hashing algorithm such as argon2id or bcrypt.                                                                                    | Must     |
| NFR-SEC-02 | All traffic shall use HTTPS in any deployed environment.                                                                                                                                 | Must     |
| NFR-SEC-03 | Session tokens shall be generated with a cryptographically secure random source and stored only as hashes.                                                                               | Must     |
| NFR-SEC-04 | The system shall limit request rates per IP address and per phone number for joining and for token lookups.                                                                              | Must     |
| NFR-SEC-05 | The system shall enforce authorisation on every request: staff can access only their own business, and customers can access only their own ticket.                                       | Must     |
| NFR-SEC-06 | All input shall be validated on the server. Database access shall use parameterised queries and output shall be encoded to prevent injection and script attacks.                         | Must     |
| NFR-SEC-07 | State-changing requests authenticated by cookies shall be protected against cross-site request forgery.                                                                                  | Must     |
| NFR-SEC-08 | Secrets shall not be committed to the repository. Configuration shall be supplied through environment variables, and a file `.env.example` shall list the required names without values. | Must     |
| NFR-SEC-09 | The failure of an authentication or token check shall not reveal whether a given phone number, email, or ticket exists.                                                                  | Should   |

### 6.4 Privacy (NFR-PRV)

| ID         | Requirement                                                                                                                                  | Priority |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-PRV-01 | The system shall collect only the data needed to operate: name, phone number, ticket data, and staff email.                                  | Must     |
| NFR-PRV-02 | A customer's phone number shall be visible only to staff of the business whose queue they joined.                                            | Must     |
| NFR-PRV-03 | The system shall not collect or use the customer's location.                                                                                 | Must     |
| NFR-PRV-04 | Personal data of tickets in a terminal status should be anonymised or deleted after a configurable retention period. The default is 90 days. | Should   |
| NFR-PRV-05 | The system shall not use third-party tracking or advertising cookies.                                                                        | Must     |

### 6.5 Usability and Accessibility (NFR-USE)

| ID         | Requirement                                                                                                                                                                      | Priority |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-USE-01 | The customer interface shall be designed for mobile screens first and shall be usable at a width of 360 pixels.                                                                  | Must     |
| NFR-USE-02 | The staff dashboard shall be usable on tablet and desktop screens, and every common action shall be reachable with one click from the dashboard.                                 | Must     |
| NFR-USE-03 | The customer interface should meet WCAG 2.1 level AA, including sufficient contrast, keyboard operation, and text alternatives.                                                  | Should   |
| NFR-USE-04 | Status shall not be conveyed by colour alone.                                                                                                                                    | Should   |
| NFR-USE-05 | Destructive staff actions other than closing the queue shall rely on undo (FR-UNDO) instead of confirmation dialogs. Closing the queue shall require confirmation (FR-QUEUE-05). | Must     |
| NFR-USE-06 | Error messages shall state what went wrong and what the user can do next.                                                                                                        | Should   |

### 6.6 Internationalisation (NFR-I18N)

| ID          | Requirement                                                                                                                          | Priority |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| NFR-I18N-01 | The v1 interface shall be in English.                                                                                                | Must     |
| NFR-I18N-02 | All user-visible text shall be stored in translation files and not embedded in code, so that additional languages can be added.      | Should   |
| NFR-I18N-03 | Layouts should use direction-neutral styling so that right-to-left languages such as Arabic can be supported later without redesign. | Should   |

### 6.7 Compatibility (NFR-COMP)

| ID          | Requirement                                                                                                                                                     | Priority |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-COMP-01 | The interfaces shall work in the two most recent major versions of Chrome, Edge, Firefox, and Safari, and in Safari on iOS 16.4 or later and Chrome on Android. | Must     |
| NFR-COMP-02 | Where a browser does not support notifications, the system shall still function through the live page.                                                          | Must     |

### 6.8 Maintainability (NFR-MNT)

| ID         | Requirement                                                                                                                                                     | Priority |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-MNT-01 | The status transitions in Section 4.4 shall be implemented in one place in the server and covered by automated tests, including tests of forbidden transitions. | Must     |
| NFR-MNT-02 | Concurrency-sensitive actions (Call next, check-in versus expiry, Undo) shall be covered by automated tests that run them simultaneously.                       | Must     |
| NFR-MNT-03 | Server domain logic should have at least 80 percent automated test coverage.                                                                                    | Should   |
| NFR-MNT-04 | The repository shall run automated linting and tests on every push.                                                                                             | Should   |
| NFR-MNT-05 | Database changes shall be made through versioned migrations.                                                                                                    | Must     |
| NFR-MNT-06 | Documentation in `docs/` shall be updated in the same change as any requirement or design change.                                                               | Should   |

### 6.9 Observability (NFR-OBS)

| ID         | Requirement                                                                                                      | Priority |
| ---------- | ---------------------------------------------------------------------------------------------------------------- | -------- |
| NFR-OBS-01 | The server shall write structured logs that include a request identifier, and shall not log passwords or tokens. | Should   |
| NFR-OBS-02 | The server shall expose a health-check endpoint.                                                                 | Should   |
| NFR-OBS-03 | The system could report unhandled errors to an error-tracking service.                                           | Could    |

### 6.10 Deployment (NFR-DEP)

| ID         | Requirement                                                                                                                          | Priority |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| NFR-DEP-01 | The complete system (client, server, worker, database, and message store) shall start with a single container-orchestration command. | Must     |
| NFR-DEP-02 | Configuration shall be supplied through environment variables, with no environment-specific values in the source code.               | Must     |

---

## 7. External Interfaces

### 7.1 User Interfaces

| Interface              | Users     | Notes                                                                                                                      |
| ---------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------- |
| Customer web interface | Customers | Mobile first. Screens: join, ticket (one view for each status), excuse form, check-in. Wireframes are in `docs/ui/`.       |
| Staff web interface    | Staff     | Dashboard (now serving, queue list, not-arrived list, walk-in form), queue settings, QR code page, login and registration. |

### 7.2 Software Interfaces

| Interface                                            | Purpose                                            |
| ---------------------------------------------------- | -------------------------------------------------- |
| Web browser notification and service worker features | Delivering optional notifications to customers.    |
| QR code generation library                           | Generating the queue's check-in code.              |
| Relational database                                  | Persistent storage of all data.                    |
| In-memory message store                              | Distributing real-time events and scheduling jobs. |

### 7.3 Communication Interfaces

| Interface                       | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| HTTPS                           | All client-to-server requests.            |
| WebSocket or Server-Sent Events | Real-time updates from server to clients. |

No SMS, email, or third-party messaging provider is used in v1.

---

## 8. Out of Scope and Future Work

The following are classified as "Won't (this release)".

| Item                                               | Notes                                                         |
| -------------------------------------------------- | ------------------------------------------------------------- |
| Entrance display screen                            | A read-only page showing the current number and the QR code.  |
| Delay broadcast                                    | A staff action that informs all waiting customers of a delay. |
| Phone number verification (OTP)                    | Reduces fake tickets.                                         |
| SMS and messaging notifications                    | Reliable alerts without browser permission.                   |
| Measured service time                              | Rolling average calculated from the event log.                |
| Multiple queues per business and multiple services | The data model keeps this possible (BR-01).                   |
| Several tickets in service at once                 | For businesses with parallel service points (OI-01).          |
| Customer accounts                                  | Persistent identity and history for returning customers.      |
| Analytics dashboard                                | Wait times, busiest hours, no-show rate.                      |
| Customer feedback                                  | A rating after service.                                       |
| Arabic interface and right-to-left layout          | Prepared for by NFR-I18N-02 and NFR-I18N-03.                  |
| Priority tickets                                   | Would require a controlled exception to BR-03.                |
| Location-based check-in                            | Raises privacy and accuracy concerns.                         |

---

## 9. Open Issues

| ID    | Issue                                                                                                  | Current assumption                                                        |
| ----- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| OI-01 | Should a queue be able to serve several tickets at once, for example a restaurant with several tables? | No. One at a time in v1 (BR-16).                                          |
| OI-02 | Does the ticket display number restart each day?                                                       | Yes, per business day (FR-JOIN-08).                                       |
| OI-03 | Should waiting tickets expire if never called, for example after a long period?                        | No. They remain until called, cancelled, deleted, or the queue is closed. |
| OI-04 | Should a business have several staff accounts with different permissions?                              | One role only. Additional accounts are optional (FR-AUTH-05).             |
| OI-05 | Should a not-arrived customer who scans the QR code notify staff?                                      | No. Not defined in v1.                                                    |
| OI-06 | What retention period is appropriate for personal data?                                                | 90 days (NFR-PRV-04).                                                     |
| OI-07 | Is the alert threshold of travel time plus 5 minutes suitable?                                         | Yes, to be reviewed after real use.                                       |

---

## 10. Traceability

Each requirement group derives from decisions recorded in the planning discussion and will be linked to design documents, tests, and tracked issues as they are created.

| Requirement group         | Primary source                                     | Design document | Test plan    | GitHub issues |
| ------------------------- | -------------------------------------------------- | --------------- | ------------ | ------------- |
| FR-JOIN, FR-SES, FR-TKT   | Customer journey and customer screens              | To be linked    | To be linked | To be linked  |
| FR-AUTH, FR-QUEUE         | Queue configuration decisions                      | To be linked    | To be linked | To be linked  |
| FR-CALL, FR-WALK, FR-LATE | Serving model, ticket lifecycle, sequence diagrams | To be linked    | To be linked | To be linked  |
| FR-EST, FR-TRV            | Wait estimate rule, travel-time feature            | To be linked    | To be linked | To be linked  |
| FR-NOT, FR-WRK            | Architecture, edge-case analysis                   | To be linked    | To be linked | To be linked  |
| FR-UNDO, FR-AUD           | Edge-case analysis, data model                     | To be linked    | To be linked | To be linked  |
| NFR-\*                    | Edge-case analysis, security considerations        | To be linked    | To be linked | To be linked  |

A complete requirement-to-test table will be maintained in `docs/traceability.md`.

---

## 11. Revision History

| Version | Date            | Description    |
| ------- | --------------- | -------------- |
| 0.1     | 5 December 2026 | Initial draft. |
