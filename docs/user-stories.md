# Dory: User Stories

| | |
|---|---|
| **Project** | Dory, a virtual queue reservation system |
| **Document** | User stories with acceptance criteria |
| **Version** | 0.1 (Draft) |
| **Date** | 5 December 2026 |
| **Location in repository** | `docs/user-stories.md` |
| **Parent document** | `docs/requirements.md` |

---

## Table of Contents

1. [Purpose and Conventions](#1-purpose-and-conventions)
2. [Epic 1: Joining and Identity](#2-epic-1-joining-and-identity)
3. [Epic 2: Tracking a Ticket](#3-epic-2-tracking-a-ticket)
4. [Epic 3: Staff Account and Queue Setup](#4-epic-3-staff-account-and-queue-setup)
5. [Epic 4: Running the Queue](#5-epic-4-running-the-queue)
6. [Epic 5: Late Customers](#6-epic-5-late-customers)
7. [Epic 6: Undo and Audit](#7-epic-6-undo-and-audit)
8. [Coverage Matrix](#8-coverage-matrix)
9. [Non-Functional Verification](#9-non-functional-verification)
10. [Using This Document on GitHub](#10-using-this-document-on-github)
11. [Revision History](#11-revision-history)

---

## 1. Purpose and Conventions

### 1.1 Purpose

This document describes the behaviour of Dory from the point of view of its users. Each story states who needs something and why, and each carries acceptance criteria that can be turned directly into automated or manual tests. The stories refine the requirements in `docs/requirements.md`; they do not replace them. If the two documents disagree, the requirements document governs and this document shall be corrected.

### 1.2 Roles

| Role | Description |
|---|---|
| Customer | A guest who joins a queue to receive a service. |
| Staff | A member of the business who manages the queue. |
| System | Automatic behaviour performed by the server or the background worker. |

### 1.3 Story Format

Each story has the following parts:

- **Identifier:** `US-NN`, unique and never reused.
- **Statement:** "As a (role), I want (capability), so that (benefit)."
- **Priority:** the highest MoSCoW priority among the requirements the story covers (Must, Should, or Could).
- **Requirements:** the requirement and business rule identifiers the story implements.
- **Acceptance criteria:** numbered `AC1`, `AC2`, and so on, each written as Given, When, Then. A criterion is referenced as, for example, `US-27-AC2`.

### 1.4 Definition of Ready

A story is ready to be implemented when:

- its requirement identifiers are listed and the requirements are not marked as open issues;
- every acceptance criterion is unambiguous and testable;
- any screen it needs has a wireframe or a clear description in `docs/ui/`.

### 1.5 Definition of Done

A story is done when:

- every acceptance criterion has a passing automated test, or a documented manual test where automation is not practical;
- the code is reviewed and merged to the main branch through a pull request;
- the linting and test pipeline passes;
- documentation affected by the change is updated in the same pull request;
- no known defect remains open against the story.

---

## 2. Epic 1: Joining and Identity

### US-01: View a queue before joining

**As a** customer, **I want** to see the state of a queue before I join, **so that** I can decide whether to wait.

**Priority:** Must | **Requirements:** FR-JOIN-01, FR-JOIN-02

**Acceptance criteria**

- **AC1.** Given a queue with a QR code or link, when I open it, then I see the business name, the queue state, the number of tickets ahead, and the estimated wait range.
- **AC2.** Given the queue state is open, when the page loads, then a join form is available.
- **AC3.** Given no ticket is ahead, when the page loads, then I see that I would be next instead of a wait range.

### US-02: Join the queue

**As a** customer, **I want** to join a queue with my name and phone number, **so that** I do not have to wait on site.

**Priority:** Must | **Requirements:** FR-JOIN-03, FR-JOIN-04, FR-JOIN-05, FR-JOIN-08, FR-JOIN-09, BR-02

**Acceptance criteria**

- **AC1.** Given I enter a valid name and phone number, when I submit, then a ticket with status waiting is created and I see my ticket page.
- **AC2.** Given I leave the name empty or enter an invalid phone number, when I submit, then no ticket is created and I see an error that names the invalid field.
- **AC3.** Given the travel time field, when I open it, then I can choose 5, 10, 15, 30, or 45 minutes, and I can also leave it empty.
- **AC4.** Given I joined successfully, when the ticket page opens, then I see a prompt to save my personal link and an optional prompt to allow notifications.
- **AC5.** Given two customers join on the same day, when both succeed, then their display numbers are different and the later joiner has the higher queue key.

### US-03: Joining is blocked when the queue does not accept customers

**As a** customer, **I want** to be told when I cannot join, **so that** I am not confused by a failed attempt.

**Priority:** Must | **Requirements:** FR-JOIN-06, BR-15

**Acceptance criteria**

- **AC1.** Given the queue is paused, when I try to join, then no ticket is created and I see a message that the queue is not accepting new customers right now.
- **AC2.** Given the queue is closed, when I try to join, then no ticket is created and I see a message that the queue is closed.
- **AC3.** Given the queue is paused and I already hold an active ticket, when I open my ticket page, then my ticket continues to work normally.

### US-04: Avoid duplicate tickets

**As a** customer, **I want** the system to recognise that I already have a ticket, **so that** I do not lose my place by joining twice.

**Priority:** Must | **Requirements:** FR-JOIN-07, BR-10, NFR-REL-02

**Acceptance criteria**

- **AC1.** Given I hold an active ticket, when I submit the join form again with the same phone number, then no new ticket is created and my existing ticket is shown.
- **AC2.** Given two join requests with the same phone number arrive at the same moment, when both are processed, then exactly one active ticket exists afterwards.
- **AC3.** Given my previous ticket reached a terminal status, when I join again, then a new ticket is created.

### US-05: Return to my ticket automatically

**As a** customer, **I want** my browser to remember my ticket, **so that** I can close the page and come back without re-entering anything.

**Priority:** Must | **Requirements:** FR-SES-01, FR-SES-02, FR-SES-03, NFR-SEC-03

**Acceptance criteria**

- **AC1.** Given I joined a queue, when I close the browser and open the site again, then my current ticket page is shown without a new login or form.
- **AC2.** Given I have no active ticket, when I open the site, then I see the join page and not an error.
- **AC3.** Given I joined, when the session cookie is inspected, then it has the HttpOnly, Secure, and SameSite attributes.
- **AC4.** Given a session was created, when the database is inspected, then only a hash of the token is stored.

### US-06: Restore my ticket with the saved link

**As a** customer, **I want** to restore my ticket from a saved link, **so that** I can recover it if my browser data is cleared or I change device.

**Priority:** Must | **Requirements:** FR-SES-04, FR-SES-05, FR-SES-07

**Acceptance criteria**

- **AC1.** Given I am on my ticket page, when I use the copy control, then my personal link is placed on the clipboard.
- **AC2.** Given I open my personal link in another browser, when the page loads, then my ticket page is shown and a new session is created for that browser.
- **AC3.** Given I know only a phone number, when I try to reach a ticket by entering it, then no ticket is revealed and no recovery is offered.
- **AC4.** Given a personal link with an incorrect token, when it is opened, then no ticket information is shown and the response does not reveal whether the ticket exists.

### US-07: Session lifetime

**As a** customer, **I want** my session to stay valid while I need it, **so that** I can still see the outcome of my ticket afterwards.

**Priority:** Should | **Requirements:** FR-SES-06

**Acceptance criteria**

- **AC1.** Given my ticket is active, when any amount of time passes, then my session remains valid.
- **AC2.** Given my ticket reached a terminal status, when less than 24 hours have passed, then I can still open my ticket page and see the outcome.
- **AC3.** Given my ticket reached a terminal status, when more than 24 hours have passed, then my session is no longer valid and I see the join page.

---

## 3. Epic 2: Tracking a Ticket

### US-08: Track my position and wait

**As a** customer, **I want** to see my position and estimated wait update live, **so that** I know when to leave.

**Priority:** Must | **Requirements:** FR-TKT-01, FR-TKT-02, FR-EST-01, FR-EST-02, FR-NOT-01, BR-13, BR-14

**Acceptance criteria**

- **AC1.** Given three tickets are ahead of mine, no ticket has a terminal status, and the average service time is 12 minutes, when I view my ticket, then I see "30 to 45 minutes".
- **AC2.** Given a ticket ahead of me is served, when the change occurs, then my page updates my position and range without a reload.
- **AC3.** Given a ticket ahead of me is not-arrived, when the estimate is calculated, then that ticket is counted.
- **AC4.** Given a ticket ahead of me has expired, been deleted, or been cancelled, when the estimate is calculated, then that ticket is not counted.
- **AC5.** Given the business changes the average service time, when I next view my ticket, then the estimate reflects the new value.

### US-09: Leave the queue

**As a** customer, **I want** to leave the queue, **so that** I free my place if my plans change.

**Priority:** Must | **Requirements:** FR-TKT-03, TR-04

**Acceptance criteria**

- **AC1.** Given my ticket is waiting, when I choose to leave the queue, then its status becomes cancelled.
- **AC2.** Given I left the queue, when other customers view their tickets, then their positions and ranges are updated.
- **AC3.** Given I left the queue, when I view my ticket page, then I see a confirmation and an option to join again.

### US-10: Be called and see the countdown

**As a** customer, **I want** to be told clearly when it is my turn and how long I have, **so that** I can arrive in time.

**Priority:** Must | **Requirements:** FR-TKT-04, BR-05

**Acceptance criteria**

- **AC1.** Given staff call my ticket, when the change occurs, then my page shows that I should head over now and shows a countdown to the arrival deadline.
- **AC2.** Given my device clock is five minutes wrong, when I view the countdown, then it still matches the deadline provided by the server.
- **AC3.** Given my ticket was called, when I close and reopen the page, then the countdown resumes at the correct remaining time.

### US-11: Check in by scanning the QR code

**As a** customer, **I want** to confirm my arrival by scanning the business QR code, **so that** staff know I am here.

**Priority:** Must | **Requirements:** FR-TKT-05, TR-05, NFR-SEC-09

**Acceptance criteria**

- **AC1.** Given my ticket is called, when I scan the business QR code, then my ticket status becomes arrived and my page confirms the check-in.
- **AC2.** Given my ticket is waiting, when I scan the QR code, then my status does not change and I am told that I have not been called yet.
- **AC3.** Given my ticket has a terminal status or is not-arrived, when I scan the QR code, then my status does not change.
- **AC4.** Given I check in, when staff view the dashboard, then my ticket shows as arrived.

### US-12: Cancel when I cannot make it

**As a** customer, **I want** to cancel after being called, **so that** the business can move on without waiting for me.

**Priority:** Must | **Requirements:** FR-TKT-06, TR-07

**Acceptance criteria**

- **AC1.** Given my ticket is called, when I choose "I can't make it", then I am offered two choices: cancel my ticket, or tell the business I will be late.
- **AC2.** Given I choose to cancel, when I confirm, then my status becomes cancelled and my grace period ends.
- **AC3.** Given I cancelled, when staff view the dashboard, then my ticket no longer appears in the active list.

### US-13: Tell the business I will be late

**As a** customer, **I want** to give an excuse and an estimated arrival time, **so that** staff can decide how to treat my ticket.

**Priority:** Must | **Requirements:** FR-TKT-06, FR-TKT-07, FR-TKT-08, BR-06

**Acceptance criteria**

- **AC1.** Given my ticket is called or not-arrived, when I open the excuse form, then I can enter up to 200 characters and choose an arrival estimate of 15, 30, or 45 minutes.
- **AC2.** Given I enter more than 200 characters, when I submit, then the form is rejected with a clear message.
- **AC3.** Given my ticket is called, when I submit an excuse, then the ticket remains called and the grace period is not extended.
- **AC4.** Given I submitted an excuse, when staff view the ticket, then they can see my excuse and my estimate.
- **AC5.** Given my ticket is waiting, arrived, in-service, or terminal, when I try to open the excuse form, then it is not offered.

### US-14: Understand the final outcome

**As a** customer, **I want** a clear message when my ticket ends, **so that** I know what happened and what to do next.

**Priority:** Must | **Requirements:** FR-TKT-09

**Acceptance criteria**

- **AC1.** Given my ticket is served, cancelled, deleted, or expired, when I open my ticket page, then I see a message specific to that outcome.
- **AC2.** Given any terminal status, when I read the page, then it offers a way to join again.
- **AC3.** Given my ticket is arrived or in-service, when I open my page, then I see the matching waiting or "being served" message.

### US-15: Receive a "leave soon" alert

**As a** customer, **I want** to be warned when I should start travelling, **so that** I arrive just in time.

**Priority:** Should | **Requirements:** FR-TRV-01, FR-TRV-02, FR-TRV-03, FR-TRV-04, FR-JOIN-05

**Acceptance criteria**

- **AC1.** Given I entered a travel time of 15 minutes, when the lower bound of my wait range becomes 20 minutes or less, then I receive one "leave soon" alert.
- **AC2.** Given I already received the alert, when the estimate changes again, then I receive no second alert for the same ticket.
- **AC3.** Given the condition is already true when I join, when my ticket page opens, then it shows "Leave now" and no separate alert is sent.
- **AC4.** Given I received the alert, when I look at my ticket, then its status and position are unchanged.
- **AC5.** Given I entered no travel time, when the estimate changes, then I receive no alert.

### US-16: Honest and stable estimates

**As a** customer, **I want** the estimate to change visibly only when it really changes, **so that** I can trust it.

**Priority:** Should | **Requirements:** FR-EST-03, FR-EST-04

**Acceptance criteria**

- **AC1.** Given the range I see is "30 to 45 minutes", when a recalculation produces the same range, then the display does not change.
- **AC2.** Given staff use "Serve now" on a ticket that was behind mine, when my estimate increases, then I see a short message that my estimate was updated.

### US-17: Live connection that recovers

**As a** customer, **I want** my page to stay correct after a connection problem, **so that** I never act on stale information.

**Priority:** Must | **Requirements:** FR-NOT-02, FR-NOT-03, FR-NOT-06, NFR-REL-04

**Acceptance criteria**

- **AC1.** Given my connection drops and returns, when it returns, then the page reconnects and shows the current state from the server.
- **AC2.** Given the real-time connection stays unavailable, when 30 seconds pass, then the page has requested the current state at least once.
- **AC3.** Given a real-time message conflicts with the state returned by the server, when they are compared, then the page shows the server state.

### US-18: Optional browser notifications

**As a** customer, **I want** browser notifications, **so that** I am alerted even when the page is in the background.

**Priority:** Should | **Requirements:** FR-NOT-04, FR-NOT-05, NFR-COMP-02

**Acceptance criteria**

- **AC1.** Given I granted notification permission, when my ticket is called, becomes not-arrived, triggers the "leave soon" alert, or receives a correction after an undo, then I receive a notification.
- **AC2.** Given I did not grant permission, when I use the page, then the page explains that the page should stay open to receive updates, and everything else still works.
- **AC3.** Given my browser does not support notifications, when I use the site, then no error is shown and live updates work.

---

## 4. Epic 3: Staff Account and Queue Setup

### US-19: Register a business

**As** staff, **I want** to register my business, **so that** I can start using a queue.

**Priority:** Must | **Requirements:** FR-AUTH-01, FR-AUTH-02, NFR-SEC-01

**Acceptance criteria**

- **AC1.** Given I enter an email, a password, a business name, and a business type, when I submit, then my account, the business, and its single queue are created.
- **AC2.** Given the email is already registered, when I submit, then no account is created and I see a message that does not expose other account details.
- **AC3.** Given my account was created, when the database is inspected, then my password is stored only as a hash.

### US-20: Log in and see only my business

**As** staff, **I want** to log in and see only my own business, **so that** customers' data stays private.

**Priority:** Must | **Requirements:** FR-AUTH-03, FR-AUTH-04, NFR-SEC-05, NFR-PRV-02

**Acceptance criteria**

- **AC1.** Given valid credentials, when I log in, then I reach my dashboard, and when I log out, then I can no longer access it.
- **AC2.** Given invalid credentials, when I try to log in, then I am refused with a message that does not say which field was wrong.
- **AC3.** Given I am staff of business A, when I request a queue or ticket of business B, then the request is denied.
- **AC4.** Given a customer, when they request any staff page or action, then the request is denied.

### US-21: Add further staff accounts

**As** a business owner, **I want** to add more staff accounts, **so that** several people can run the queue.

**Priority:** Could | **Requirements:** FR-AUTH-05

**Acceptance criteria**

- **AC1.** Given I am the owner, when I add a staff member by email, then that person can set a password and log in to the same business.
- **AC2.** Given a staff member who is not the owner, when they try to add accounts, then the action is denied.

### US-22: Configure the queue

**As** staff, **I want** to set the queue's name and timings, **so that** estimates and timers match how my business works.

**Priority:** Must | **Requirements:** FR-QUEUE-01, FR-QUEUE-02, FR-QUEUE-03, FR-QUEUE-07, BR-05, BR-08

**Acceptance criteria**

- **AC1.** Given a new queue, when I open its settings, then the grace period shows 10 minutes and the expiry period shows 120 minutes.
- **AC2.** Given I enter an average service time outside 1 to 240, a grace period outside 1 to 60, or an expiry period outside 15 to 1440 minutes, when I save, then the change is rejected with a message that states the allowed range.
- **AC3.** Given I change the average service time, when I save, then all waiting customers' estimates reflect it on their next update.
- **AC4.** Given a ticket was called before I changed the grace period, when I save the change, then that ticket keeps its original deadline.

### US-23: Open, pause, or close the queue

**As** staff, **I want** to control whether the queue accepts new customers, **so that** I can manage load and closing time.

**Priority:** Must | **Requirements:** FR-QUEUE-04, BR-15

**Acceptance criteria**

- **AC1.** Given the queue is open, when I pause it, then new joins are refused and existing tickets continue to be processed.
- **AC2.** Given the queue is paused, when I open it, then new joins are accepted again.
- **AC3.** Given the queue state, when I view the dashboard, then the current state is always visible.

### US-24: Close the queue safely

**As** staff, **I want** to close the queue with a clear view of the consequences, **so that** nobody is lost silently at closing time.

**Priority:** Must | **Requirements:** FR-QUEUE-05, TR-15, NFR-USE-05

**Acceptance criteria**

- **AC1.** Given I choose to close the queue, when the confirmation appears, then it shows the number of tickets in each status.
- **AC2.** Given I confirm, when the queue closes, then waiting, called, and not-arrived tickets become expired and their customers are notified.
- **AC3.** Given I confirm, when the queue closes, then arrived and in-service tickets continue and can still be served.
- **AC4.** Given I cancel the confirmation, when I return to the dashboard, then nothing has changed.

### US-25: Get the business QR code

**As** staff, **I want** to download or print the queue's QR code, **so that** customers can check in at the entrance.

**Priority:** Must | **Requirements:** FR-QUEUE-06

**Acceptance criteria**

- **AC1.** Given I open the QR code page, when it loads, then I see the code and can download or print it.
- **AC2.** Given a called customer scans the printed code, when the scan completes, then they are checked in as described in US-11.
- **AC3.** Given the code is fixed per queue, when I reopen the page later, then the same code is shown.

---

## 5. Epic 4: Running the Queue

### US-26: See the whole queue at a glance

**As** staff, **I want** a dashboard that shows who is waiting and who is being served, **so that** I can run the queue without confusion.

**Priority:** Must | **Requirements:** FR-CALL-01, FR-CALL-09, FR-EST-05, FR-NOT-01

**Acceptance criteria**

- **AC1.** Given active tickets exist, when I open the dashboard, then they are listed in ascending queue-key order with number, name, status, and source.
- **AC2.** Given a waiting ticket has a travel time, when I view it, then its travel time and estimated wait are shown.
- **AC3.** Given a ticket is in service, when I view the dashboard, then a "now serving" area shows that ticket and its elapsed service time.
- **AC4.** Given any customer or staff action changes a ticket, when it occurs, then my dashboard updates without a reload.

### US-27: Call the next customer

**As** staff, **I want** to call the next waiting customer, **so that** they start travelling while I serve someone else.

**Priority:** Must | **Requirements:** FR-CALL-02, FR-CALL-03, BR-04, TR-03

**Acceptance criteria**

- **AC1.** Given several waiting remote tickets, when I press "Call next", then the one with the lowest queue key becomes called, its grace period starts, and the customer is notified.
- **AC2.** Given an arrived walk-in has a lower queue key than the next waiting ticket, when I press "Call next", then the walk-in is not affected and the waiting remote ticket is called.
- **AC3.** Given no ticket is waiting, when I press "Call next", then nothing changes and I see a clear message.

### US-28: Mark a called customer as arrived

**As** staff, **I want** to mark a called customer as arrived myself, **so that** I can check in someone who cannot scan the code.

**Priority:** Must | **Requirements:** FR-CALL-04, TR-06

**Acceptance criteria**

- **AC1.** Given a ticket is called, when I mark it as arrived, then its status becomes arrived and its grace period ends.
- **AC2.** Given a ticket is not called, when I try to mark it as arrived, then the action is refused.
- **AC3.** Given I marked the ticket as arrived, when the customer views their page, then they see the checked-in message.

### US-29: Serve the next arrived customer

**As** staff, **I want** to start service for the next customer who is present, **so that** no one has to wait for travel.

**Priority:** Must | **Requirements:** FR-CALL-05, FR-CALL-06, BR-04, BR-16, TR-12

**Acceptance criteria**

- **AC1.** Given several arrived tickets, when I press "Serve next", then the one with the lowest queue key becomes in-service.
- **AC2.** Given a called remote ticket has a lower key than an arrived walk-in, when I press "Serve next", then the walk-in is served and the called ticket is unaffected.
- **AC3.** Given no ticket is arrived, when I press "Serve next", then nothing changes and I see a clear message.
- **AC4.** Given a ticket is already in service, when I press "Serve next", then the action is refused with a message to mark the current ticket as served first.

### US-30: Mark a ticket as served

**As** staff, **I want** to finish the current service, **so that** the next customer can be served.

**Priority:** Must | **Requirements:** FR-CALL-07, TR-13

**Acceptance criteria**

- **AC1.** Given a ticket is in service, when I mark it as served, then its status becomes served and the "now serving" area is empty.
- **AC2.** Given the ticket becomes served, when the event log is read, then it contains the in-service and served timestamps.
- **AC3.** Given no ticket is in service, when I try to mark served, then the action is not available.

### US-31: Delete a ticket

**As** staff, **I want** to remove a ticket, **so that** I can clear entries that should not be in the queue.

**Priority:** Must | **Requirements:** FR-CALL-08, TR-14

**Acceptance criteria**

- **AC1.** Given a ticket is waiting, called, arrived, or not-arrived, when I delete it, then its status becomes deleted and I may enter a reason.
- **AC2.** Given a ticket is in service or terminal, when I try to delete it, then the action is refused.
- **AC3.** Given I deleted a ticket, when the customer views their page, then they are told that staff removed the ticket and can join again.
- **AC4.** Given I deleted a ticket by mistake, when I use undo within 10 seconds, then the ticket is restored as described in US-44.

### US-32: Warning for unusually long service

**As** staff, **I want** a warning when a service takes unusually long, **so that** I notice a ticket I may have forgotten to close.

**Priority:** Should | **Requirements:** FR-CALL-10

**Acceptance criteria**

- **AC1.** Given the average service time is 12 minutes, when a ticket has been in service for more than 36 minutes, then the dashboard shows a warning on that ticket.
- **AC2.** Given the ticket is marked served, when the status changes, then the warning disappears.

### US-33: The queue order cannot be changed

**As** staff and as a customer, **I want** the order to be fixed, **so that** the queue is fair and predictable.

**Priority:** Must | **Requirements:** FR-CALL-11, BR-02, BR-03

**Acceptance criteria**

- **AC1.** Given the dashboard, when I look for ways to reorder tickets, then none exist, including drag and drop.
- **AC2.** Given the server interface, when any request attempts to change a queue key other than through "Add to end", then it is rejected.
- **AC3.** Given a sequence of actions that does not include "Add to end", when the queue is inspected afterwards, then the relative order of all remaining tickets equals their original order.

### US-34: Safe simultaneous actions

**As** staff, **I want** simultaneous or repeated actions to be handled safely, **so that** two people using the dashboard cannot corrupt the queue.

**Priority:** Must | **Requirements:** FR-CALL-12, FR-CALL-13, FR-CALL-14, NFR-REL-01, NFR-MNT-02

**Acceptance criteria**

- **AC1.** Given two staff press "Call next" at the same moment, when both are processed, then two different tickets are called, or one request is refused with the "no ticket waiting" message, and no ticket is called twice.
- **AC2.** Given my dashboard shows a ticket as waiting but it was cancelled a moment ago, when I act on it, then the system responds with a conflict and my dashboard refreshes.
- **AC3.** Given I double-click a button or my connection resends a request with the same request identifier, when it is processed, then the effect occurs exactly once.
- **AC4.** Given a customer checks in at the same moment the grace period ends, when both are processed, then exactly one wins and the final status is consistent with the event log.

### US-35: Add a walk-in

**As** staff, **I want** to add a customer who is physically present, **so that** walk-ins and remote customers share one queue.

**Priority:** Must | **Requirements:** FR-WALK-01, FR-WALK-02, FR-WALK-04, BR-11, BR-12, TR-02

**Acceptance criteria**

- **AC1.** Given I enter a name and optionally a phone number, when I add the walk-in, then a ticket is created with status arrived, source walk-in, and a queue key equal to the current time.
- **AC2.** Given a walk-in ticket exists, when I look at its available actions, then I can delete it or serve it in order, and I cannot call it or move it.
- **AC3.** Given a walk-in ticket exists, when estimates are calculated for later tickets, then the walk-in is counted as ahead of them.
- **AC4.** Given the queue is closed, when I try to add a walk-in, then the action is refused.

### US-36: Avoid duplicating a remote customer

**As** staff, **I want** to be warned when a walk-in matches a remote ticket, **so that** the same person does not occupy two places.

**Priority:** Should | **Requirements:** FR-WALK-03, BR-10

**Acceptance criteria**

- **AC1.** Given a remote ticket with phone number X is active, when I add a walk-in with phone number X, then the system prompts me to mark that ticket as arrived instead.
- **AC2.** Given I accept the prompt, when it completes, then the remote ticket becomes arrived and no new ticket is created.
- **AC3.** Given I decline the prompt, when it completes, then no duplicate is created.

---

## 6. Epic 5: Late Customers

### US-37: A called ticket becomes not-arrived

**As** staff, **I want** a customer who does not arrive to be moved aside automatically, **so that** I do not have to watch the clock.

**Priority:** Must | **Requirements:** FR-LATE-01, FR-LATE-02, BR-06, TR-08

**Acceptance criteria**

- **AC1.** Given a ticket was called and the grace period ends without check-in, when the timer fires, then its status becomes not-arrived.
- **AC2.** Given the customer checked in before the timer fired, when the timer fires, then the status stays arrived.
- **AC3.** Given a ticket became not-arrived, when the change occurs, then the customer is notified and offered the excuse form.
- **AC4.** Given a ticket became not-arrived, when I view the dashboard, then it appears in the not-arrived list and no longer in the main queue.

### US-38: Review not-arrived tickets

**As** staff, **I want** to see why a customer is late and for how long I can still act, **so that** I can decide fairly.

**Priority:** Must | **Requirements:** FR-LATE-03, FR-LATE-08, BR-06

**Acceptance criteria**

- **AC1.** Given not-arrived tickets exist, when I open the dashboard, then each shows the excuse if any, the estimated arrival if any, and the time remaining before expiry.
- **AC2.** Given a customer submitted an excuse, when I view the dashboard, then the system has not changed the ticket's status because of it.

### US-39: Serve a late customer at once

**As** staff, **I want** to serve a late customer immediately when they arrive, **so that** I can resolve the case without making them wait again.

**Priority:** Must | **Requirements:** FR-LATE-04, FR-LATE-05, BR-07, BR-16, TR-09

**Acceptance criteria**

- **AC1.** Given a not-arrived ticket and no ticket in service, when I choose "Serve now", then the ticket becomes in-service.
- **AC2.** Given a ticket is already in service, when I choose "Serve now", then the action is refused with a message to finish the current service first.
- **AC3.** Given I used "Serve now", when other customers view their tickets, then any customer whose estimate increased sees an update message as in US-16.

### US-40: Put a late customer at the end of the queue

**As** staff, **I want** to place a late customer at the end of the line, **so that** they keep a place without cutting ahead.

**Priority:** Must | **Requirements:** FR-LATE-04, BR-02, BR-07, TR-10

**Acceptance criteria**

- **AC1.** Given a not-arrived ticket, when I choose "Add to end", then its status becomes arrived and its queue key equals the current time.
- **AC2.** Given I used "Add to end", when the queue is inspected, then the ticket appears after every other active ticket and no other ticket's queue key has changed.
- **AC3.** Given the ticket is now arrived, when I use "Serve next" repeatedly, then it is served in order after the tickets that were already ahead.

### US-41: Apply a penalty

**As** staff, **I want** to record a no-show against a customer, **so that** the business can analyse repeat no-shows.

**Priority:** Must | **Requirements:** FR-LATE-04, FR-LATE-06, BR-09

**Acceptance criteria**

- **AC1.** Given a not-arrived ticket, when I apply a penalty, then the customer's no-show counter increases by one and the ticket is marked as penalised.
- **AC2.** Given a penalty was applied, when I view the ticket, then its status is unchanged.
- **AC3.** Given the ticket is already penalised, when I try to apply a penalty again, then the action is refused and the counter does not change.
- **AC4.** Given a customer has a counter above zero, when they join a queue, then they are not blocked or restricted.

### US-42: Not-arrived tickets expire

**As** staff, **I want** old not-arrived tickets to close automatically, **so that** the list does not grow without limit.

**Priority:** Must | **Requirements:** FR-LATE-07, BR-08, TR-11

**Acceptance criteria**

- **AC1.** Given a ticket has been not-arrived for the full expiry period (default 120 minutes), when the timer fires, then its status becomes expired.
- **AC2.** Given a ticket has expired, when I try any action on it, then the action is refused.
- **AC3.** Given a ticket has expired, when the customer opens their page, then they are told it expired and can join again, creating a new ticket with a new queue key.
- **AC4.** Given I used "Serve now", "Add to end", or "Delete" before expiry, when the timer fires, then the ticket is not changed to expired.

### US-43: Timers that survive restarts

**As** the system owner, **I want** timers to be reliable, **so that** no ticket is stranded when the server restarts.

**Priority:** Must | **Requirements:** FR-WRK-01, FR-WRK-02, FR-WRK-03, NFR-REL-03

**Acceptance criteria**

- **AC1.** Given a ticket's grace deadline passes while the server or worker is stopped, when the system starts again, then the ticket becomes not-arrived within one scan interval.
- **AC2.** Given the same timer action is run twice, when both runs finish, then the ticket has changed once and only one event was recorded.
- **AC3.** Given a ticket changed status before its timer fired, when the timer fires, then it has no effect.

---

## 7. Epic 6: Undo and Audit

### US-44: Undo my last action

**As** staff, **I want** to undo a mistaken action quickly, **so that** a misclick does not cost a customer their place.

**Priority:** Must | **Requirements:** FR-UNDO-01, FR-UNDO-02, FR-UNDO-03, FR-UNDO-04, FR-UNDO-05, FR-UNDO-06, BR-17, TR-16

**Acceptance criteria**

- **AC1.** Given I performed a staff action, when it completes, then an "Undo" control is shown for 10 seconds.
- **AC2.** Given I press "Undo" within 10 seconds and no later event affected the ticket, when it is processed, then the ticket returns to its previous status and previous queue key, and any counter I changed is reversed.
- **AC3.** Given I called a customer and then undo, when it is processed, then the grace period is cancelled and the ticket is waiting again at its original position.
- **AC4.** Given 10 seconds have passed, when I look for the control, then it is no longer offered.
- **AC5.** Given a later event affected the ticket, for example the customer cancelled, when I press "Undo", then it is refused with a message explaining why.
- **AC6.** Given a grace-period end or an expiry occurred, when I look for undo, then none is offered for that automatic event.
- **AC7.** Given I used undo, when the event log is read, then the undo appears as its own record.

### US-45: Correct the customer after an undo

**As** a customer, **I want** to be told when a call or removal was reversed, **so that** I am not misled.

**Priority:** Should | **Requirements:** FR-UNDO-07, FR-NOT-04

**Acceptance criteria**

- **AC1.** Given I was notified that I was called and staff then undo the call, when the undo completes, then I receive a message that I am still in the queue and my current position.
- **AC2.** Given I was notified that staff deleted my ticket and staff then undo the deletion, when the undo completes, then I receive a message that my ticket is restored.
- **AC3.** Given I was never notified of the undone action, when the undo completes, then I receive no message.

### US-46: Keep a trustworthy event log

**As** the system owner, **I want** every status change recorded permanently, **so that** statistics and disputes can be resolved from facts.

**Priority:** Must | **Requirements:** FR-AUD-01, FR-AUD-02, FR-AUD-03, BR-18

**Acceptance criteria**

- **AC1.** Given any status change, when it completes, then an event is stored with the ticket, previous status, new status, previous queue key, actor type (customer, staff, or system), and timestamp.
- **AC2.** Given the application interface, when I look for any way to edit or delete an event, then none exists.
- **AC3.** Given tickets that were served, when a report is produced, then the average service duration can be computed from the in-service and served events without using the current ticket state.

---

## 8. Coverage Matrix

Every functional requirement is covered by at least one story. Where a requirement is listed under several stories, the first story is its primary one.

| Requirement group | Requirements | Stories |
|---|---|---|
| FR-JOIN | 01 to 09 | US-01, US-02, US-03, US-04, US-15 |
| FR-SES | 01 to 07 | US-05, US-06, US-07 |
| FR-TKT | 01 to 09 | US-08, US-09, US-10, US-11, US-12, US-13, US-14 |
| FR-AUTH | 01 to 05 | US-19, US-20, US-21 |
| FR-QUEUE | 01 to 07 | US-22, US-23, US-24, US-25 |
| FR-CALL | 01 to 14 | US-26, US-27, US-28, US-29, US-30, US-31, US-32, US-33, US-34 |
| FR-WALK | 01 to 04 | US-35, US-36 |
| FR-LATE | 01 to 08 | US-37, US-38, US-39, US-40, US-41, US-42 |
| FR-EST | 01 to 05 | US-08, US-16, US-26 |
| FR-TRV | 01 to 04 | US-15 |
| FR-NOT | 01 to 06 | US-08, US-17, US-18, US-26 |
| FR-UNDO | 01 to 07 | US-44, US-45 |
| FR-WRK | 01 to 03 | US-43 |
| FR-AUD | 01 to 03 | US-46 |

### 8.1 Story Count by Epic and Priority

| Epic | Stories | Must | Should | Could |
|---|---|---|---|---|
| 1. Joining and Identity | 7 | 6 | 1 | 0 |
| 2. Tracking a Ticket | 11 | 8 | 3 | 0 |
| 3. Staff Account and Queue Setup | 7 | 6 | 0 | 1 |
| 4. Running the Queue | 11 | 9 | 2 | 0 |
| 5. Late Customers | 7 | 7 | 0 | 0 |
| 6. Undo and Audit | 3 | 2 | 1 | 0 |
| **Total** | **46** | **38** | **7** | **1** |

---

## 9. Non-Functional Verification

Non-functional requirements are not written as stories because they apply across features. They are verified as follows. The detailed plan will be maintained in `docs/testing/test-plan.md`.

| Group | Verification method |
|---|---|
| NFR-PERF | Load test with a script simulating 500 customers and 20 staff on one small server; measure response and propagation times. |
| NFR-REL | Automated concurrency tests (US-04-AC2, US-34), restart tests (US-43), and database constraint tests. |
| NFR-SEC | Automated authorisation tests (US-20), review of cookie attributes and hashing (US-05, US-19), rate-limit tests, dependency scanning in the pipeline. |
| NFR-PRV | Review of stored fields and of who can read phone numbers; test of the retention job. |
| NFR-USE | Manual checks at 360 pixel width, keyboard-only walkthrough, and an automated accessibility scan. |
| NFR-I18N | Code review that no user-visible text is hard-coded; a test with a second dummy language file. |
| NFR-COMP | Manual checks on the supported browser list. |
| NFR-MNT | Coverage report and pipeline status. |
| NFR-OBS | Manual check of log output and the health-check endpoint. |
| NFR-DEP | Starting the full system from a clean checkout with one command. |

---

## 10. Using This Document on GitHub

Each story becomes one GitHub issue with the title `US-NN: story title`. The issue body contains the statement, the requirement identifiers, and the acceptance criteria as a checklist. Suggested labels:

| Label group | Values |
|---|---|
| Epic | `epic:joining`, `epic:tracking`, `epic:staff-setup`, `epic:running`, `epic:late`, `epic:undo-audit` |
| Priority | `priority:must`, `priority:should`, `priority:could` |
| Side | `client`, `server`, `both` |

Commit messages and pull requests should reference the story, for example `US-27: implement call next with atomic selection`. When a story is finished, the corresponding row in `docs/traceability.md` is completed with the test names that verify each acceptance criterion.

---

## 11. Revision History

| Version | Date | Description |
|---|---|---|
| 0.1 | 5 December 2026 | Initial draft: 46 stories in 6 epics. |
