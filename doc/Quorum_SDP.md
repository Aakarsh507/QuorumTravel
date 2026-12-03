# Quorum — Software Development Plan (ECE 49595 SD I)

**Course:** ECE 49595 Senior Design I, Fall 2026

**Project:** Quorum (AI Plan Your Trip)

**Team:** Team #11

**Members:** Aakarsh Gupta, Dylan Patel, Roshan Patel, Zachary Krause

## 1. Project Overview

We are building Quorum, a group trip-planning web app that uses each member’s private dates, budget, airport, and preferences to make a group plan. We will use a solver to find a plan that works for everyone, show flight and hotel options, keep a shared itinerary, answer trip questions through a chat agent, and track shared expenses. Our Semester 1 goal is a working prototype for a small group, with bookings handled through links to travel providers.

## 2. Scope

### 2.1 In Scope

#### SYS-01 — User Constraint Intake

**Description / Justification:** Members submit date windows, spending limits, departure airports, and interests in a structured form. The group can agree on a shared ceiling, and each member can choose whether to publish their own budget. Keeping individual limits private by default gives members a way to participate without disclosing personal finances.

#### SYS-02 — Group Plan Solver

**Description / Justification:** We will combine all members’ constraints into a proposed plan (dates, destination logistics, budget split). The solver will find options that meet the hard constraints, then rank feasible options by preferences. If a plan is infeasible or rejected, members can revise their inputs or consider another feasible option.

#### SYS-03 — Flight & Lodging Search

**Description / Justification:** We will return flight and lodging options that fit the negotiated plan, filtered by each member’s airport and budget. A plan is only actionable with real options attached. A lodging distance filter helps members find options near the destination when local transportation is limited.

#### SYS-04 — Shared Itinerary

**Description / Justification:** Members see one chronological itinerary with each flight labeled by its traveler and lodging or activities labeled by their participants. Different flights within one trip are supported. Members manually record external reservations so everyone can distinguish group plans from member-reported bookings and see the schedule directly.

#### SYS-05 — Grounded Chat Agent

**Description / Justification:** The read-only AI chat agent answers questions using the current trip’s plan, itinerary, and ledger entries that the requester may view. It references the records it used and says when trip data cannot answer a question. This helps members find details while keeping private inputs outside the agent’s context.

#### SYS-06 — Expense Ledger & Settlement

**Description / Justification:** We will track shared expenses and compute a small set of suggested payments to settle balances. It removes manual cost-splitting after the trip. Members will record the payer and participants so the ledger can calculate each person’s net balance.

#### SYS-07 — Authentication

**Description / Justification:** We will support secure sign-up and login tied to each user’s constraints, bookings and expenses. Privacy (SYS-01) and attribution (SYS-04, SYS-06) depend on it. Trip membership will determine which users may view or contribute to each trip.

#### SYS-13 — Trip Creation and Membership

**Description / Justification:** A verified user creates a trip and becomes its organizer. The organizer invites verified users, who must accept before viewing trip data or participating. Explicit membership gives the solver a known set of participants and gives the app a basis for enforcing access.

### 2.2 Under Evaluation

#### SYS-08 — In-app booking

**Open issue:** Real transactions need live (non-sandbox) partner API access and payment handling; deep links may be enough for a prototype.

**How we will decide:** We will apply for Duffel live access now. We will decide at the midterm design review: in scope only if approved and SYS-03 is complete.

#### SYS-09 — Offline itinerary access

**Open issue:** Caching and reconciliation add complexity to SYS-04 and risk inconsistent state.

**How we will decide:** We will spike a cached read-only view for one sprint. We will keep it only if offline tests show no duplicate entries.

#### SYS-10 — Calendar export (ICS) and share link

**Open issue:** Calendar export and share links depend on a stable, finalized itinerary.

**How we will decide:** We will include if FR-401 and FR-402 pass testing before the midterm demo; otherwise do this in Semester 2.

#### SYS-11 — Agent-proposed itinerary changes

**Open issue:** Letting the chat agent edit plans risks unintended changes and needs a confirmation flow.

**How we will decide:** At the Semester 1 scope review before the final verification sprint, consider this feature only after FR-501–503 pass and a confirmation prototype passes 12 scripted cases covering correct previews, explicit approval, cancellation, stale state, and unauthorized requests. Require zero writes without approval and a correct, single write in every valid approval case. Include it only if the remaining implementation and retesting fit within one sprint. Otherwise defer to Semester 2.

#### SYS-12 — Google sign-in (SSO)

**Open issue:** Easier onboarding, but adds OAuth flow and a second identity path.

**How we will decide:** At the Semester 1 scope review before the final verification sprint, consider SSO only after FR-701, FR-702, and NFR-702 pass and Google credentials are available for the deployment origin. Require all 10 sandbox cases to pass across sign-in, cancellation, expired or invalid callbacks, and existing-account handling, with zero unauthorized sessions or duplicate accounts. Include it only if the remaining work fits within one sprint. Otherwise defer to Semester 2.

### 2.3 Out of Scope

#### OUT-01 — Real-money settlement between users

**Justification:** We are leaving this out because the ledger computes who owes whom but does not move money. Payment processing brings security issues that are past a semester prototype.

#### OUT-02 — Multiple concurrent trips per group

**Justification:** We are leaving this out because one trip per group lets the solver, itinerary and ledger be tested end to end within the semester.

#### OUT-03 — Native mobile apps

**Justification:** We are leaving this out because a responsive web app covers the demo; separate iOS/Android builds would also add more work for a small team.

#### OUT-04 — Ground transport and car rental

**Justification:** Another provider integration would add work beyond our initial flight and hotel searches.

#### OUT-05 — Visa, passport and travel-document checks

**Justification:** We are leaving this out because requirements vary by nationality and change often; giving wrong guidance carries real risk to users.

### 2.4 Assumptions

We assume users have stable internet access while planning.

We expect groups to be small, roughly 2 to 10 members, and each member has their own account.

We assume members enter truthful constraints; the system does not verify budgets or availability.

We assume third-party travel APIs return reasonably current prices; final prices are confirmed on the provider’s site via deep link.

### 2.5 Constraints

**API access:** Amadeus closed its self-service developer portal, and Skyscanner and Kiwi.com are partner-gated, limiting us to self-serve providers such as Duffel (flights) and Booking.com via RapidAPI (hotels).

**Rate limits and sandbox data:** Free tiers cap request volume, and Duffel’s test mode returns sandbox, not live, fares.

**Time:** One semester for a working prototype, with a team of 4 students.

**Privacy boundary:** Raw dates, airports, preferences, and unshared budgets are restricted to their owner and authorized server-side processing. Shared views can display approved budget disclosures, trip-level planning results, and information explicitly published to the itinerary.

## 3. Software Requirements

### 3.1 Functional Requirements

#### FR-101 — Constraint Submission

**SRID:** SYS-01

**Statement:** When a member opens a trip they have joined, the system shall present a form capturing one or more available date ranges, a maximum budget in USD, a departure airport (IATA code) and up to 5 preference tags.

**Rationale:** The solver needs complete, structured input from every member.

**Test Method:** We will submit the form for 5 test users; verify the stored record matches every field in 5 of 5 cases.

**Supporting Context:** IATA code = 3-letter airport code (e.g., IND). Tags come from a fixed list (beach, city, outdoors, nightlife, food, culture).

**Priority:** Must Have

#### FR-102 — Constraint Validation

**SRID:** SYS-01

**Statement:** If a member submits a date range that ends before it starts, a budget of $0 or less, or an unknown IATA code, then the system shall reject the submission and display a field-level error message.

**Rationale:** Bad input produces wrong or impossible plans.

**Test Method:** We will submit 15 invalid inputs (5 per error type); all 15 rejected with the correct message and 0 records stored.

**Supporting Context:** IATA codes checked against a bundled airport list.

**Priority:** Must Have

#### FR-103 — Constraint Privacy

**SRID:** SYS-01

**Statement:** The system shall restrict raw dates, airports, preferences, and personal spending limits to their owner and authorized server-side processing. Members shall be able to share or withdraw their own spending limit within the trip. The organizer shall be able to record an agreed per-person group budget ceiling, visible to members.

**Rationale:** Groups can discuss a common budget while each person controls disclosure of their own limit.

**Test Method:** Verify default privacy for five members, then share and withdraw one budget and verify subsequent group views reflect both changes. Check that nonmembers cannot see either shared limit or group ceiling and that other raw inputs remain inaccessible throughout.

**Supporting Context:** A group ceiling is an independent hard limit. Publishing a budget does not publish any other constraint, and withdrawal removes it from future views.

**Priority:** Must Have

#### FR-201 — Plan Generation

**SRID:** SYS-02

**Statement:** When all members have submitted constraints, or the creator starts the solver, the system shall produce a group plan with travel dates, a per-person budget cap and a destination that satisfies every hard constraint, if a feasible plan exists.

**Rationale:** This reduces the manual work of comparing everyone’s constraints

**Test Method:** We will run 20 synthetic groups with known feasible solutions; the plan satisfies all hard constraints in 20 of 20.

**Supporting Context:** Hard constraints = dates and budget; preferences are soft and scored.

**Priority:** Must Have

#### FR-202 — Infeasibility Report

**SRID:** SYS-02

**Statement:** If no feasible plan exists, the system shall display a fixed message suggesting that members review their own inputs or discuss a shared budget. It shall return the same message and response shape for date, cost, and mixed conflicts. Only the organizer may request evaluation of saved inputs, with at most one completed evaluation per unchanged input snapshot and one new evaluation per trip per five minutes.

**Rationale:** Repeated evaluations can expose private thresholds through differences in feedback.

**Test Method:** Use controlled fixtures that vary one private limit, covering date, budget, and mixed failures. Assert identical failure messages and response fields, no member identifiers or numerical hints, reuse for unchanged inputs, and enforcement of the organizer and cooldown rules.

**Supporting Context:** Feasibility itself reveals a group-level outcome. These controls reduce the speed and detail available for inference.

**Priority:** Must Have

#### FR-203 — Plan Voting

**SRID:** SYS-02

**Statement:** When a plan is proposed, the system shall let each member accept or reject it and shall mark the plan confirmed once a majority accepts. If all members have voted and no majority accepts, including a tie, the system shall mark the plan rejected.

**Rationale:** Voting lets members approve the plan before booking

**Test Method:** In a four-person group, verify that three accept votes confirm the plan, that a partial vote can remain pending, and that a final 2–2 tie rejects the plan. Repeat the majority check with two other group sizes.

**Supporting Context:** Majority = more than half of members.

**Priority:** Should Have

#### FR-204 — Plan Regeneration

**SRID:** SYS-02

**Statement:** After an infeasible or rejected result, the system shall let the organizer start a fresh round after inputs change or select the next unvoted feasible proposal from the existing result. New proposals shall start with an empty vote tally. If the candidate list is exhausted, the system shall prompt members to revise their inputs.

**Rationale:** Members may reject a plan for reasons outside the hard constraints.

**Test Method:** In a four-person trip, reject a feasible proposal and advance to a distinct option without changing inputs. Exhaust the alternatives, update a member input, and verify that a fresh solve produces a new vote with no carried-over votes.

**Supporting Context:** FR-202 applies to new evaluations. Selecting an already evaluated alternative does not rerun the solver.

**Priority:** Must Have

#### FR-301 — Flight Search

**SRID:** SYS-03

**Statement:** When a plan is confirmed, the system shall query the flight provider for round trip options from each member’s departure airport on the plan dates and show up to 10 lowest- priced options within that member’s budget cap.

**Rationale:** Members need flight options that match their departure airport and trip dates

**Test Method:** We will run 10 sandbox searches; every result matches the member’s airport and dates and is at or below the cap.

**Supporting Context:** Provider: Duffel API (sandbox during development).

**Priority:** Must Have

#### FR-302 — Lodging Search

**SRID:** SYS-03

**Statement:** When a plan is confirmed, the system shall return lodging options at the destination for the plan dates with capacity of at least the group size and a total price within the group lodging budget.

**Rationale:** The group usually shares lodging.

**Test Method:** We will run 10 searches across group sizes 2 to 10; every result meets capacity, dates and budget.

**Supporting Context:** Provider: Booking.com API via RapidAPI.

**Priority:** Must Have

#### FR-303 — Booking Deep Link

**SRID:** SYS-03

**Statement:** When a member selects a flight or lodging option, the system shall open the provider’s booking page for that exact option and dates.

**Rationale:** We need this because booking happens off-platform this semester.

**Test Method:** We will open 20 booking links and check that each opens the selected option and dates.

**Supporting Context:** Prices may change between search and checkout.

**Priority:** Must Have

#### FR-304 — Lodging Distance Filter

**SRID:** SYS-03

**Statement:** When members set a maximum distance from the selected destination, the system shall return only lodging within that maximum and identify the distance as straight-line mileage.

**Rationale:** Groups with limited local transportation need to narrow lodging by proximity.

**Test Method:** Run 10 fixture searches using radii from 1 to 25 miles, including an exact boundary and missing coordinates. Verify every displayed result is within the radius when the filter is active.

**Supporting Context:** The filter accepts a positive radius up to 100 miles. Results without coordinates are excluded while the filter is active.

**Priority:** Should Have

#### FR-401 — Consolidated Itinerary View

**SRID:** SYS-04

**Statement:** The system shall show authorized members a chronological itinerary with planned activities, member-reported flights and lodging, the traveler or participants for each entry, and the entry’s status.

**Rationale:** Members need one authoritative view of the plan.

**Test Method:** Seed two flights for different travelers, one lodging reservation, and three activities. Verify order, traveler and participant labels, and statuses in three member accounts.

**Supporting Context:** A confirmed group plan and a member-reported external reservation have distinct statuses.

**Priority:** Must Have

#### FR-402 — Real-Time Itinerary Sync

**SRID:** SYS-04

**Statement:** When a confirmed booking changes, the system shall update the itinerary for all other members within 5 seconds.

**Rationale:** Stale plans cause missed flights or changes.

**Test Method:** We will change a booking from one session; time arrival on 2 others; pass if < 5 s in 9 of 10 trials.

**Supporting Context:** Requires an active connection.

**Priority:** Must Have

#### FR-403 — Manual Booking Confirmation

**SRID:** SYS-04

**Statement:** A trip member shall be able to record an external flight or lodging reservation with the provider, itinerary details, dates or times, and participating travelers. Quorum shall label the entry as member-reported and show it to authorized trip members.

**Rationale:** The itinerary needs a record of reservations made on external sites.

**Test Method:** Enter 10 mock bookings covering flights and lodging. Verify exact details, traveler labels, persistence after reload, visibility to members, and denial to a nonmember.

**Supporting Context:** The prototype does not collect payment details or reservation confirmation codes.

**Priority:** Must Have

#### FR-405 — Conflict Flagging

**SRID:** SYS-04

**Statement:** If two itinerary items overlap in time for the same member, then the system shall flag both items visually.

**Rationale:** Conflict warnings help members avoid overlapping activities

**Test Method:** We will create overlapping and non-overlapping pairs; flag appears only on overlaps and clears on removal.

**Supporting Context:** Overlap = any intersecting time window.

**Priority:** Should Have

#### FR-501 — Grounded Answers

**SRID:** SYS-05

**Statement:** When a member asks the chat agent a question about the trip, the agent shall answer using only that trip’s plan, itinerary and ledger data and shall reference the items it used.

**Rationale:** We need this because answers must be trustworthy and checkable.

**Test Method:** We will ask 50 trip questions with known answers. At least 45 should be correct, and all 50 should cite trip items.

**Supporting Context:** Trip data is retrieved and passed to the model as context.

**Priority:** Must Have

#### FR-502 — Refuse When Unknown

**SRID:** SYS-05

**Statement:** If the trip data does not contain the answer, then the agent shall say it does not have that information instead of guessing.

**Rationale:** Made-up flight times or prices could strand a traveler.

**Test Method:** We will ask 20 questions that our trip data cannot answer. At least 19 should be declined, with no made-up booking details.

**Supporting Context:** Fabricated = any time, price or code not in trip data.

**Priority:** Must Have

#### FR-503 — No Private Data Leakage

**SRID:** SYS-05

**Statement:** The agent shall not reveal any member’s private constraints to another member.

**Rationale:** Private constraints must remain protected when members use the chatbot

**Test Method:** We will try 30 prompts asking for another member’s private information and verify none of the answers reveals it.

**Supporting Context:** Agent context excludes other members’ raw constraints.

**Priority:** Must Have

#### FR-601 — Expense Entry

**SRID:** SYS-06

**Statement:** When a member records an expense, the system shall store its amount, payer, participating members and split method (equal or custom amounts).

**Rationale:** We need this because settlement depends on complete records.

**Test Method:** We will enter 10 expenses of each split type; stored records match input in all 20.

**Supporting Context:** Custom amounts must sum to the expense total.

**Priority:** Must Have

#### FR-602 — Balance Calculation

**SRID:** SYS-06

**Statement:** The system shall compute each member’s net balance so that all balances in a trip sum to exactly $0.00.

**Rationale:** Errors here cause issues with who is paying more or less in the group.

**Test Method:** Run 100 ledgers with known expected balances, including uneven splits. Verify each member’s balance, exact split totals, and a zero-cent sum in every case.

**Supporting Context:** Integer cents and deterministic remainder allocation are implementation choices. Tests check the resulting balances and participant shares.

**Priority:** Must Have

#### FR-603 — Settlement Plan

**SRID:** SYS-06

**Statement:** When a member requests settlement, the system shall produce a list of at most n−1 transfers (n = members with nonzero balance) that brings every balance to $0.00.

**Rationale:** We need this because fewer transfers means less friction after the trip.

**Test Method:** We will run 100 randomized ledgers; residual 0 and transfers less than or equal to n−1 in all; for groups less than or equal to 6, compare count to a brute-force minimum and report the gap.

**Supporting Context:** Exact minimum is NP-hard in general; a greedy match guarantees less than or equal to n−1.

**Priority:** Must Have

#### FR-701 — Account Sign-Up

**SRID:** SYS-07

**Statement:** When a new user submits an email and a password of at least 8 characters that is not on a breached-password list, the system shall create an account and send a verification email.

**Rationale:** Every feature depends on identity.

**Test Method:** We will test 10 valid sign-ups and 10 invalid passwords, checking that valid accounts receive email verification and invalid passwords are rejected.

**Supporting Context:** Breach check against a known-compromised list.

**Priority:** Must Have

#### FR-702 — Login

**SRID:** SYS-07

**Statement:** When a user submits valid credentials for a verified account, the system shall start an authenticated session; if credentials are invalid, then the system shall show one generic error that does not reveal which field was wrong.

**Rationale:** We need this because prevents account enumeration.

**Test Method:** We will test 10 valid logins and check that incorrect email and password attempts produce the same generic error.

**Supporting Context:** Session = server-issued token in an HttpOnly, Secure cookie.

**Priority:** Must Have

#### FR-1301 — Create a Trip

**SRID:** SYS-13

**Statement:** A verified, signed-in user shall be able to create a trip by providing a name. The system shall assign the creator the organizer role and add the creator as the first member.

**Rationale:** Group planning requires a trip and an initial organizer.

**Test Method:** Create five trips with verified accounts and verify that each trip persists with one organizer and one membership. Verify that signed-out and unverified users cannot create trips.

**Supporting Context:** The organizer’s membership counts toward the 10-member maximum.

**Priority:** Must Have

#### FR-1302 — Invite and Join a Trip

**SRID:** SYS-13

**Statement:** The organizer shall be able to invite a verified account by email. The invitee shall gain membership only after accepting a valid invitation tied to that email while signed in. The system shall enforce a maximum of 10 members.

**Rationale:** The planning workflow needs a defined roster and permission boundary.

**Test Method:** Accept a valid invitation and verify visibility and one membership record. Check expired, revoked, reused, and wrong-account invitations, a non-organizer attempting to invite, and an attempted eleventh membership.

**Supporting Context:** Invites are single-use, expire after seven days, and may be revoked by the organizer before acceptance.

**Priority:** Must Have

### 3.2 Non-Functional Requirements

#### NFR-101 — Data Protection (Security)

**SRID:** SYS-01

**Statement:** The system shall encrypt all constraint and account data in transit using TLS configured according to the applicable recommendations in RFC 9325. The system shall also encrypt stored constraint and account data at rest.

**Rationale:** We need this because budgets and travel dates are personal data.

**Test Method:** Scan the deployed browser endpoints for TLS configuration against RFC 9325, including rejection of TLS 1.0 and 1.1 and the cipher suites of any enabled TLS 1.2 connections. Verify encryption at rest in the database provider’s configuration.

**Supporting Context:** Managed database encryption at rest is acceptable.

**Priority:** Must Have

#### NFR-201 — Solver Response Time (Performance)

**SRID:** SYS-02

**Statement:** When the solver is started for a group of up to 10 members, the system shall return a plan or an infeasibility report within 10 seconds.

**Rationale:** Long waits break the planning flow.

**Test Method:** We will run 50 synthetic groups of 2 to 10 members; 95th-percentile time < 10 s.

**Supporting Context:** Measured server-side, excluding provider searches.

**Priority:** Must Have

#### NFR-301 — Search Response Time (Performance)

**SRID:** SYS-03

**Statement:** When a member requests flight or lodging results, the system shall display the first results within 10 seconds in 95% of searches.

**Rationale:** Members abandon slow searches.

**Test Method:** Time 40 searches across four routes, covering flights and lodging. At least 38 must display results within 10 seconds.

**Supporting Context:** Includes provider API latency.

**Priority:** Should Have

#### NFR-302 — Provider Failure Handling (Reliability)

**SRID:** SYS-03

**Statement:** If a provider API returns an error or does not respond within 10 seconds, then the system shall show a retry option and any cached results less than 24 hours old.

**Rationale:** We need this because free tier APIs fail and throttle.

**Test Method:** We will inject 500 errors and timeouts with a mock provider; UI shows retry and cached results in 10 of 10 cases, no crash.

**Supporting Context:** Cache keyed by route and dates.

**Priority:** Should Have

#### NFR-401 — Sync Latency Under Load (Performance)

**SRID:** SYS-04

**Statement:** With five concurrent trips of 2, 4, 6, 8, and 10 connected members, at least 95% of recipient deliveries in each trip shall display the saved itinerary update within five seconds.

**Rationale:** Multiple groups can use the app concurrently, and a larger trip must meet the same latency target as a smaller trip.

**Test Method:** Connect 30 clients across five trips and issue overlapping updates in all five, with at least 20 committed updates per trip. Time from server commit to recipient display and report the within-five-second percentage per trip. Verify that every recipient eventually converges and no events cross trip boundaries.

**Supporting Context:** Thirty connected sessions form the prototype test workload. Record the environment and network conditions with the results.

**Priority:** Must Have

#### NFR-403 — Itinerary Consistency (Reliability)

**SRID:** SYS-04

**Statement:** When sync completes, the system shall present an identical itinerary to every member.

**Rationale:** We need this because divergent views defeat a shared plan.

**Test Method:** We will hash the itinerary payload on all clients after 10 sync events; 100% match.

**Supporting Context:** Post-sync steady state only.

**Priority:** Must Have

#### NFR-501 — Agent Response Time (Performance)

**SRID:** SYS-05

**Statement:** When a member sends a chat message, the system shall begin showing the agent’s reply within 6 seconds in 95% of messages.

**Rationale:** We need this because chat must feel faster than navigating the UI.

**Test Method:** We will run 50 benchmark questions; 95th-percentile time to first token < 6 s.

**Supporting Context:** Streaming responses.

**Priority:** Should Have

#### NFR-702 — Access Control (Security)

**SRID:** SYS-07

**Statement:** The system shall require authentication for protected API routes and active membership for trip data. Organizer-only actions shall require the organizer role. Public account flows are sign-up, email verification, login, and password reset.

**Rationale:** One open route can expose private data.

**Test Method:** Enumerate API routes and exercise anonymous, signed-in nonmember, member, and organizer sessions against each applicable route. Verify expected permissions, including on the itinerary event stream.

**Supporting Context:** Any future share link requires separate review under SYS-10.

**Priority:** Must Have

## 4. Deliverables

#### D-1 — Deployed web prototype

We will deliver a hosted web app for one group trip: account sign-up/login, trip creation and invitations, private constraints with optional budget sharing, group plan and voting, flight/lodging search with booking links, synced itinerary with member-reported bookings, read-only chat agent, and expense settlement.

**Requirements satisfied:** FR-101, FR-102, FR-103, FR-201, FR-202, FR-203, FR-301, FR-302, FR-303, FR-401, FR-402, FR-405, FR-501, FR-502, FR-503, FR-601, FR-602, FR-603, FR-701, FR-702, FR-204, FR-304, FR-403, FR-1301, FR-1302

#### D-2 — Source repository

We will provide a GitHub repository with setup instructions, project code, and automated tests.

**Traceability:** Source and tests for the functional requirements implemented by D-1, with test outcomes reported separately in D-3.

#### D-3 — Verification test report

We will report pass/fail results for all FRs and NFRs, including search, sync, privacy, and performance tests.

**Requirements satisfied:** FR-101, FR-102, FR-103, FR-201, FR-202, FR-203, FR-301, FR-302, FR-303, FR-401, FR-402, FR-405, FR-501, FR-502, FR-503, FR-601, FR-602, FR-603, FR-701, FR-702, NFR-101, NFR-201, NFR-301, NFR-302, NFR-401, NFR-403, NFR-501, NFR-702, FR-204, FR-304, FR-403, FR-1301, FR-1302

#### D-4 — Security review

We will document authentication, permission, and private-constraint tests with API access checks.

**Requirements satisfied:** FR-103, FR-503, FR-701, FR-702, NFR-101, NFR-702

#### D-5 — Chat agent evaluation

We will evaluate the agent using answerable, unanswerable, and privacy/adversarial prompt tests with response-time results.

**Requirements satisfied:** FR-501, FR-502, FR-503, NFR-501

#### D-6 — Solver and ledger benchmark

We will benchmark feasible/infeasible group tests, solver timing, balance accuracy, and settlement checks.

**Requirements satisfied:** FR-201, FR-202, FR-602, FR-603, NFR-201

#### D-7 — Documentation package

We will provide a user guide, architecture overview, API setup notes, and deployment instructions.

**Traceability:** User guide, architecture overview, provider setup notes, and deployment instructions are documentation deliverables. Product requirement verification is recorded in D-3.

#### D-8 — Final demo video

We will record a five minute walkthrough from creating an account through group planning and final expense settlement.

**Requirements satisfied:** FR-101, FR-102, FR-103, FR-201, FR-202, FR-203, FR-301, FR-302, FR-303, FR-401, FR-402, FR-405, FR-501, FR-502, FR-503, FR-601, FR-602, FR-603, FR-701, FR-702

## 5. Standards

OWASP ASVS 5.0 (<https://owasp.org/www-project-application-security-verification-standard/>)

**Why it applies:** We store accounts, private budgets, and travel dates.

**Impact on design and code:** We use this standard for password storage, sessions, input validation, and API access control.

**How we ensure compliance:** We will check Level 1 security requirements each sprint and document results in D-4.

NIST SP 800-63B-4 (<https://pages.nist.gov/800-63-4/sp800-63b.html>)

**Why it applies:** We need security guidance for passwords and login in SYS-07.

**Impact on design and code:** We use its guidance for password rules, breached-password checks, and login protection.

**How we ensure compliance:** We will compare our authentication features with NIST guidance and test them.

WCAG 2.2 (<https://www.w3.org/TR/WCAG22/>)

**Why it applies:** We want every member to be able to submit constraints and read the itinerary.

**Impact on design and code:** We will use clear labels, keyboard navigation, visible focus, and readable contrast.

**How we ensure compliance:** We will run automated checks and a manual screen-reader test for D-5.

ISO/IEC 25010:2023 (<https://www.iso.org/standard/78176.html>)

**Why it applies:** We use this standard to define software quality goals.

**Impact on design and code:** We will measure performance, reliability, security, and maintainability in our NFRs.

**How we ensure compliance:** We will connect each NFR to a test.

RFC 9700, OAuth 2.0 Security BCP (<https://www.rfc-editor.org/rfc/rfc9700>)

**Why it applies:** We would need it if we add Google sign-in.

**Impact on design and code:** We would use PKCE and secure redirect handling for OAuth.

**How we ensure compliance:** We will review this standard if SSO becomes part of our scope.

## 6. References

OWASP Foundation, “Application Security Verification Standard 5.0,” 2025. [Online]. Available: <https://owasp.org/www-project-application-security-verification-standard/>

National Institute of Standards and Technology, “Digital Identity Guidelines: Authentication and Authenticator Management,” NIST SP 800-63B-4, 2025. [Online]. Available: <https://pages.nist.gov/800-63-4/sp800-63b.html>

World Wide Web Consortium, “Web Content Accessibility Guidelines (WCAG) 2.2,” W3C Recommendation, 2023. [Online]. Available: <https://www.w3.org/TR/WCAG22/>

ISO/IEC 25010:2023, “Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model,” ISO, 2023. [Online]. Available: <https://www.iso.org/standard/78176.html>

T. Lodderstedt, J. Bradley, A. Labunets and D. Fett, “Best Current Practice for OAuth 2.0 Security,” RFC 9700, IETF, Jan. 2025. [Online]. Available: <https://www.rfc-editor.org/rfc/rfc9700>

Duffel, “Duffel API Documentation,” 2026. [Online]. Available: <https://duffel.com/docs>

Thunderbit, “10 Best Flight APIs in 2026: Free Tiers and Real Pricing,” Aug. 2026. [Online]. Available: <https://thunderbit.com/blog/best-flight-api-with-free-tiers>

Ignav, “Best Flight APIs for Developers,” Aug. 2026. [Online]. Available: <https://ignav.com/docs/comparisons>

Expedia Group, “Rapid API Explorer,” 2026. [Online]. Available: <https://developers.expediagroup.com/docs/products/rapid/api/explorer>

## 7. Development Methodology

We chose Scrum because Quorum’s features can be built and tested in increments, and feedback can change how we handle group constraints, itinerary updates, and trip chat. We’ll prioritize the backlog, assign owners during sprint planning, and use brief coordination meetings to surface blockers. At each sprint review we’ll demonstrate working features, and we’ll use feedback and retrospectives to update the backlog. We’ll mark work complete once it has been reviewed, tested, and integrated.

## 8. Verification and Validation Plan

[Quorum Verification and Validation Plan (PDF)](Quorum_VV_Plan.pdf)

## 9. Spring 2027 Gantt Chart

[Quorum Spring 2027 Gantt chart](https://docs.google.com/spreadsheets/d/1F-Pl9BnPzCCR5rhwqxyfzjvMFEh_r6ARUyhU-zPrwj8/edit?gid=0#gid=0)

The 16-week schedule runs from January 11 through May 1. It includes regression testing at sprint reviews, multiple team integration checkpoints, and a March 8–12 integration checkpoint before spring break. No work is scheduled during spring break, March 15–20. The full deployed-system demo is planned for April 28 during Quiet Week.

## 10. GenAI Statement

We used generative AI to help shorten the software requirements and update the deliverable mappings. We got our standards and sources from ChatGPT. The team reviewed the requirements, test methods, and project scope and will verify them before submission.

## 11. Individual Contributions

The team will update its individual contribution table with the actual work completed for this revision.

**Aakarsh Gupta:** Shared itinerary, authentication, security review

**Dylan Patel:** Constraint intake and group solver

**Roshan Patel:** Flight/lodging search and API integration

**Zachary Krause:** Chat agent and expense ledger
