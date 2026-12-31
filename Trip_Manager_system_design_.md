# Trip Manager — System Design

A collaborative group trip planning and management system that organizes roles, permissions, itinerary decisions, travel bookings, budgeting, route discovery, communication, and traveler safety in one place.

---

## Roles

Each participant in a trip group is assigned a role that defines what they can contribute, manage, and finalize.

| # | Role                        | Description & Primary Responsibility                                                                                                                                                                                             |
| - | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | **Owner**             | Creator and top-level administrator of the trip group. Creates the group, adds members, assigns roles, gives final sign-off on destinations, meet point, and itinerary, approves Finance Manager bills, controls member exits, and resolves cross-manager conflicts. |
| 2 | **Members**           | General trip participants. Participate in group chat, suggest destinations and itinerary items, vote in advisory polls, upload trip photos, participate in check-ins, and submit payment/bill entries for review.                |
| 3 | **Location Selector** | Coordinates destinations and routes. Proposes starting points, destinations, and the meet point for Owner sign-off, discovers nearby visit points, and runs advisory polls for destinations and meet points.                     |
| 4 | **Finance Manager**   | Oversees trip budgeting and expenses. Recommends and finalizes the trip budget, tracks budget vs. actual spend, reviews/approves/rejects member bills, and manages settlements (cannot self-approve own bills; Owner approves). |
| 5 | **Bookings Manager**  | Handles travel and accommodation logistics. Evaluates and books transport modes, estimates fuel costs, books stays within the approved budget, uploads tickets/receipts to the vault, and runs advisory polls for stays and travel options. |

---

## Permissions

Permissions govern sensitive actions within the group so decisions and records stay controlled. They can be granted through roles as defined by the Owner.

### Core Permissions

1. **Add new roles**
   - Allows creating custom roles beyond the default set (for example, Photographer, Driver, or First-Aid Coordinator) as the trip grows or needs specialized responsibilities.
2. **Give access permissions as roles**
   - Allows assigning specific permission sets to roles and controlling which actions each role can perform across the group (read, suggest, vote, approve, finalize, or edit).
3. **Finalize the locations for trip**
   - Grants authority to move suggested places from the itinerary bucket into the confirmed, finalized trip itinerary so members share one agreed plan.
4. **Accept payment entry done by members**
   - Allows reviewing, verifying, and approving expense or payment entries submitted by members before they count toward the official group balance. When the Finance Manager submits a bill, it cannot be self-approved—the **Owner** must approve it.
5. **Final bookings entries in the trip plan**
   - Grants authority to record and lock confirmed transport and accommodation booking details (such as dates, pickup points, and reservation references) into the main trip plan.

### Group & Member Management

6. **Invite / add members**
   - Controls who can invite or bring new participants into the trip group.
7. **Approve or deny leave requests**
   - Enforces the rule that no member can leave without the Owner's permission by gating exit requests through an approval flow.
8. **Remove or kick members**
   - Allows removing inactive or disruptive members from the group when necessary.
9. **Assign or change member roles**
   - Controls who can assign, swap, or revoke roles held by group members (separate from creating roles or defining access permissions).
10. **Edit or delete custom roles**
    - Allows renaming, modifying, or removing custom roles created via *"Add new roles."*
11. **Update group settings and rules**
    - Grants authority to rename the trip, adjust trip dates, edit or toggle group rules, or archive/delete the trip group.

### Itinerary & Locations

12. **Set starting point, destination, and meet point**
    - Controls who can propose and update the starting location, primary destination(s), and meet point. **Final sign-off belongs to the Owner.**
13. **Manage the itinerary bucket**
    - Allows editing, merging, or removing member-suggested places in the itinerary bucket prior to shortlisting.
14. **Edit or unlock the final itinerary**
    - Grants authority to reorder stops, adjust schedules, or reopen confirmed itinerary items after finalization.
15. **Set route preferences / add waypoints**
    - Controls who can configure route options and add intermediate stops along the way (such as petrol pumps, restaurants, or emergency stops).

### Finance & Expense Tracking

16. **Set or finalize trip budget**
    - Allows proposing and locking in the official trip budget (optionally separating *suggest* from *finalize* permissions).
17. **Reject, edit, or delete payment entries**
    - Complements *"Accept payment entry done by members"* by allowing managers to reject, correct, or remove duplicate, erroneous, or invalid bill submissions.
18. **Mark settlements as paid / close expense ledger**
    - Grants authority to verify and mark member dues as settled and close out the trip's bill-splitting ledger.
19. **Update fuel price estimates**
    - Controls who can edit mileage assumptions and fuel-rate inputs used to calculate the expected fuel budget.
20. **Export / view full financial report**
    - Restricts access to downloading full expense ledgers, receipts, or complete financial breakdowns.

### Bookings & Travel

21. **Edit or cancel finalized bookings**
    - Complements *"Final bookings entries in the trip plan"* by allowing authorized roles to update or cancel confirmed reservations.
22. **Upload or view tickets and booking receipts**
    - Protects sensitive reservation records such as tickets, PNRs, confirmation codes, and ID-linked booking receipts.
23. **Manage cab services / travel mode selection**
    - Controls who can select, confirm, or change cab providers and other travel modes for the trip route.

### Communication, Polls & Media

24. **Send broadcast announcements**
    - Restricts posting high-priority one-to-many announcements inside group chat so urgent trip updates are separated from regular conversation.
25. **Create, close, or delete polls**
    - Limits who can launch, end, or remove official group polls for destinations, meet points, stays, and travel options.
26. **Override poll results**
    - Polls are **advisory**; this permission allows authorized managers (or the Owner) to finalize a choice different from the poll majority when needed. Finalized decisions are announced to the group and recorded in the audit trail.
27. **Moderate chat**
    - Allows pinning or deleting messages and muting members to keep group communication focused and resolve disruptions.
28. **Upload, manage, or delete trip photos**
    - Controls who can add photos to the shared trip drive, organize albums, or delete inappropriate or duplicate uploads.

### Safety & Future Scope

29. **Trigger emergency / safety alerts**
    - Allows broadcasting urgent safety notifications linked to nearby hospitals or police stations along the route.
30. **Manage AI settings / approve AI changes**
    - For the planned AI integration, controls who can configure AI features and approve AI-suggested changes to itineraries or budgets.

---

## Features

Core functional scope of the system across planning, coordination, budgeting, logistics, governance, and on-trip safety.

1. **Chat & Announcements** *(includes Broadcast system)*
   - Central group messaging capability for trip discussions, coordination, and sharing links or notes. Supports a restricted announcement mode for high-priority one-to-many updates (such as departure notices, meet-point changes, route delays, or finalized booking confirmations) governed by permission #24.
2. **Expense Tracker & Bill Splitting** *(includes Trip Cost Estimator)*
   - Tracks shared expenses, records who paid for what, divides costs among members, and manages pending settlements once payment entries are accepted. Includes trip-specific calculation logic (formerly standalone Calculator) for per-person shares, fuel splits, and cost estimates.
3. **Maps & Route Planner** *(includes Locations on the way & Expected distance)*
   - Covers route definition from the starting point through the meet point, waypoints, and destinations; calculates total expected trip distance; and identifies relevant stops directly along the route (fuel, food, stays, visit points, hospitals, and police stations).
4. **Itinerary Manager**
   - Manages the trip plan in two stages: an **itinerary bucket** (suggested places submitted by members or the Location Selector) and the **final itinerary** (shortlisted and confirmed locations ordered for the trip).
5. **Expected Fuel Budget for the Trip**
   - Calculates estimated total fuel cost using expected trip distance, vehicle mileage assumptions, and fuel-rate inputs (permission #19), feeding into overall budget planning.
6. **Travel Options for the Selected Route** *(includes Cab services)*
   - Covers available transport modes for the selected route—including cab services, train, flight, bus, and self-drive—so the group and Bookings Manager can compare options, costs, and route suitability.
7. **Place Ratings & Reviews**
   - Consolidates quantitative ratings and qualitative reviews from past travelers for destinations, restaurants, stays, and other locations to support evaluation during planning, polling, and safety screening.
8. **Upload Photos of the Trip Drive**
   - Shared media storage allowing members to upload, organize, and access photos captured during the journey and at destinations.
9. **Poll System**
   - Structured voting capability for gathering member preferences on meet points, destinations, stays, and travel options before authorized roles finalize decisions (with override governed by permission #26).
10. **Bookings & Tickets Vault**
    - Centralized repository for confirmed transport and stay records, including reservation references, PNRs, tickets, receipts, check-in/out schedules, and pickup details. Access to sensitive booking documents is governed by permission #22.
11. **Budget vs. Actual Spend Tracking**
    - Compares the finalized trip budget against cumulative approved expenses in real time, tracks remaining funds and variance, and flags potential overspending before or during the trip.
12. **Member Leave Request Flow**
    - Formal workflow requiring any member who wants to exit the trip group to submit a leave request for Owner review and approval (permission #7), ensuring group headcount, shared bookings, and expense splits remain accurate.
13. **Notifications & Reminders**
    - Automated event-driven alerts for poll deadlines, departure and meet-point times, pending payment approvals, leave requests, booking updates, and budget threshold crossings.
14. **Live Location Sharing & Group Check-In**
    - Real-time member location sharing and check-in tracking to support meet-point convergence, road-trip coordination, convoy tracking, and safety monitoring across the group.
15. **Decision / Activity Audit Trail**
    - Timestamped, immutable log of key actions and decisions—including location finalizations, budget updates, payment approvals/rejections, booking edits, leave decisions, role/permission changes, and poll overrides—providing accountability for group governance.

---

## Locations

The system tracks six categories of places to cover planning, comfort, logistics, and safety throughout the trip.

| # | Category                                                 | Details & Usage in the Trip                                                                                                                               |
| - | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | **Petrol pumps**                                   | Fuel stations along the route and near destinations to prevent refueling delays and support fuel budget planning on road trips.                           |
| 2 | **Visit points**                                   | Sightseeing spots, landmarks, and attractions near the selected destination or along the way that can be added to the itinerary bucket.                   |
| 3 | **Restaurants suggested according to the ratings** | Dining options ranked or filtered using user ratings so the group can pick reliable meal stops along the route or near stays.                             |
| 4 | **Stays**                                          | Hotels, hostels, homestays, or lodges suitable for the group, reviewed by rating and budget and polled before the Bookings Manager confirms reservations. |
| 5 | **Hospitals**                                      | Nearby medical facilities mapped along the route and around destinations for quick access during illnesses, injuries, or emergencies.                     |
| 6 | **Police stations**                                | Law-enforcement locations mapped along the route and near stays/destinations for traveler assistance, reporting issues, and emergency safety.             |

---

## Security

Safety features focus on giving the group reliable emergency access and trustworthy information when choosing places and routes.

1. **Police stations**
   - Keeps nearby police station locations readily accessible along the planned route and around destinations/stays so members know where to seek help immediately in an emergency or dispute.
2. **Reviews from other users**
   - Surfaces real experiences and feedback from past travelers for places, restaurants, and stays to help the group spot safety concerns, poor service, or risky areas before committing.
3. **Hospitals**
   - Ensures medical centers and emergency care facilities are visible along the entire trip path and near stay locations to reduce response time during health emergencies.

---

## Workflow

### Workflow Principles

- **Final sign-off authority:** The **Owner** holds final sign-off on destinations, meet point, and the final itinerary.
- **Advisory polls:** Group polls are **advisory**. Members vote to express preferences during consideration, after which the responsible manager or Owner records the final decision. Once finalized, the decision is binding, announced in group chat, and logged in the audit trail.
- **No self-approval on Finance Manager bills:** Bills submitted by the **Finance Manager** must be approved by the **Owner** before entering the official expense ledger.
- **Multi-role & Member inheritance:** A participant may hold more than one role (for example, `Owner` + `Finance Manager`). All managers inherit base **Members** actions (chatting, suggesting destinations, voting in polls, check-ins, uploading photos, and submitting bills).
- **Discussion vs. binding phase:** Objections and alternatives are welcome during the suggestion and poll phases. Once a manager or the Owner finalizes a decision, Rule 2 applies.
- **Audit trail & notifications:** Every finalization, approval, rejection, cancellation, role change, leave decision, and emergency alert emits the appropriate notification and writes a timestamped entry to the Decision / Activity Audit Trail.

### End-to-End Trip Lifecycle

#### Phase 1 — Group Setup & Planning
1. **Owner creates the trip group** and configures initial trip context, rules, and custom roles if needed.
2. **Owner adds/invites members** to the group (permission #6) and **assigns roles** (permission #9): Location Selector, Finance Manager, Bookings Manager, and Members.
3. **Location Selector proposes** starting point(s), destination(s), and meet point options, and maps route waypoints (petrol pumps, restaurants, visit points, stays, hospitals, police stations).
4. **Members and Location Selector add places** into the shared **itinerary bucket**, referencing ratings and reviews.
5. **Advisory polls run** for destinations, meet point, and key visit points. Members submit votes before poll deadlines (reminders triggered automatically).
6. **Owner reviews proposals and poll results**, shortlists approved locations, and grants **final sign-off** on destinations, meet point, and the **final itinerary** (announced to the group and logged).

#### Phase 2 — Budgeting, Bookings & Pre-Trip Lock
7. **Finance Manager calculates baseline estimates** (expected distance, fuel budget inputs, and route cost estimates) and proposes a **draft budget** aligned to the finalized itinerary.
8. **Bookings Manager evaluates travel modes** (train, flight, cab, bus, self-drive) **and stay options** matching the draft budget, ratings, and group headcount, then runs **advisory polls** for stays and travel options.
9. **Bookings Manager confirms bookings** (within the approved draft budget), records final booking entries in the trip plan, and uploads **tickets, PNRs, confirmation codes, and receipts** to the **Bookings & Tickets Vault** (permission #22).
10. **Finance Manager locks the final budget** incorporating actual booking costs and updated fuel estimates, notifies the group, and enables **Budget vs. Actual Spend Tracking**.
11. **Pre-trip readiness announcement:** Restricted announcement (permission #24) broadcasts finalized itinerary, meet point, departure schedule, and booking details. Automated reminders fire ahead of departure.

#### Phase 3 — Active Trip Execution
12. **Live location sharing & check-ins begin** as members converge at the finalized meet point and continue throughout the journey for convoy coordination and safety monitoring.
13. **En-route coordination:** Members and managers reference mapped stops along the way (petrol pumps, restaurants, hospitals, police stations) and use restricted announcements for delays, reroutes, or schedule updates.
14. **Real-time expense logging & approval:** Members submit payment entries (specifying full-group or subset split). The **Finance Manager** accepts or rejects member entries; the **Owner** approves or rejects entries submitted by the Finance Manager.
15. **Budget monitoring:** Approved expenses immediately update **Budget vs. Actual Spend Tracking** and trigger alerts when spending approaches or crosses the finalized budget.
16. **Trip media capture:** Members upload journey and destination photos to the shared trip drive; authorized moderators organize or remove duplicates/inappropriate items (permission #28).
17. **Live changes / emergencies (if needed):** Handled via the Exception & Edge-Case Flows below.

#### Phase 4 — Post-Trip Settlement & Closure
18. **Final bill submission cutoff:** A reminder notifies members to submit all remaining trip expenses before ledger review.
19. **Final reconciliation:** Finance Manager (and Owner for Finance Manager's own bills) clears all pending payment entries so **Budget vs. Actual** totals and per-member balances are finalized.
20. **Settlement & ledger closure:** Members settle owed amounts outside or through the recorded flow; Finance Manager verifies settlements, marks dues as paid, and **closes the expense ledger** (permission #18).
21. **Group archival:** Owner locks the trip record, retains the complete Decision / Activity Audit Trail and uploaded media, and archives the trip group.

### Role: Owner

- **Group & role governance:** Creates the trip group, manages member invites/removals, creates/edits/deletes custom roles, assigns/changes member roles, and updates group settings and rules.
- **Final sign-off:** Reviews itinerary bucket proposals, Location Selector recommendations, and advisory poll results; grants final sign-off on destinations, starting point, meet point, and the final itinerary (and unlocks it when mid-trip replanning is approved).
- **Finance Manager bill approval:** Reviews and accepts or rejects payment entries submitted by the Finance Manager (preventing self-approval).
- **Leave request control:** Reviews, approves, or denies member leave requests and ensures role handoff and expense/booking impact are settled before exit.
- **Conflict resolution & moderation:** Resolves disagreements between managers, moderates group chat and photo uploads, sends high-priority announcements, and handles trip closure/archival or full trip cancellation.

### Role: Location Selector

- **Propose destinations, starting points, and meet point:** Defines route options and recommends the starting point, destinations, and meet point for **Owner final sign-off**.
- **Find and suggest visit points near the selected destination:** Researches attractions and en-route stops (using ratings and reviews) and adds options to the itinerary bucket.
- **Manage itinerary bucket & route waypoints:** Organizes, merges, or removes duplicate suggestions before Owner shortlisting, and configures route stops/waypoints (permission #13, #15).
- **Run advisory polls for meet points and destinations:** Opens and closes polls to gather member preferences before submitting recommendations to the Owner.

### Role: Finance Manager

- **Suggest & finalize trip budget:** Prepares the draft budget (incorporating expected distance, fuel price estimates, and planned itinerary), then locks the final budget once booking actuals are confirmed.
- **Maintain fuel estimate inputs:** Updates mileage and fuel-rate assumptions feeding the expected fuel budget (permission #19).
- **Review member bill entries:** Verifies submitted payment entries (receipts, amounts, split scope) and **accepts** valid entries or **rejects/edits/deletes** erroneous or duplicate ones with a recorded reason (permission #4, #17).
- **Track budget vs. actual spend:** Monitors approved spending against the finalized budget and flags overspends or requests budget revisions.
- **Manage settlements & reports:** Tracks owed balances, marks settled dues as paid, closes the expense ledger post-trip, and exports financial reports when authorized (permission #18, #20).
- **Submit own bills to Owner:** Any payment entry logged by the Finance Manager routes automatically to the **Owner** for approval.

### Role: Bookings Manager

- **Evaluate & book travel modes:** Compares and arranges travel modes (train, flight, cab, bus, self-drive) for the finalized route, and coordinates fuel price estimates with the Finance Manager.
- **Book stays:** Reserves accommodations matching the finalized itinerary, group headcount, ratings, reviews, and approved budget.
- **Run advisory polls for stays and travel options:** Opens and closes polls in group chat to collect member preferences prior to booking.
- **Maintain Bookings & Tickets Vault:** Locks final booking entries in the trip plan and uploads PNRs, tickets, check-in/out times, pickup instructions, and booking receipts (permission #5, #22).
- **Handle booking updates & cancellations:** Modifies or cancels confirmed reservations when plans change (permission #21), notifies the group, and coordinates cost changes with the Finance Manager.

### Role: Members

- **Chat & receive announcements:** Participates in group coordination and acknowledges restricted broadcast announcements and reminders.
- **Suggest destinations & visit points:** Submits place ideas into the itinerary bucket during planning.
- **Vote in advisory polls:** Expresses preferences on destinations, meet points, stays, and travel options before poll deadlines.
- **Participate in live location sharing & check-ins:** Shares location during travel/meet-point phases and completes group check-ins.
- **Submit payment entries:** Logs expenses paid on behalf of the group (full group or subset split) with receipts/details for review; entries remain pending until approved (and may be edited/resubmitted if rejected).
- **Upload trip photos:** Adds photos from the journey and destinations to the shared trip drive.
- **Request to leave (if needed):** Submits a formal leave request for Owner approval rather than exiting directly.

### Exception & Edge-Case Flows

- **Member Leave Request Flow:**
  1. Member submits a leave request with optional reason.
  2. Owner is notified and reviews impact on headcount, room/transport bookings, shared splits, and pending bills.
  3. **If the leaving member holds a manager role**, the Owner must reassign that role before approving exit. *(If the **Owner** wishes to leave, ownership must be transferred first.)*
  4. **If denied:** Member remains in the group; decision is logged.
  5. **If approved:** Pending bills are resolved/reassigned, existing approved shares and booking adjustments are recalculated by the Finance Manager and Bookings Manager, the member is removed from active sharing/check-ins, and the exit is logged in the audit trail.
- **Payment Rejection & Resubmission Flow:**
  1. Approver (`Finance Manager` for members; `Owner` for Finance Manager) rejects an invalid/duplicate entry with a reason.
  2. Submitter is notified; the entry is excluded from Budget vs. Actual and bill-splitting totals.
  3. Submitter may correct and resubmit the entry, restarting review; all state transitions remain logged in the audit trail.
- **Budget Overspend Flow:**
  1. When cumulative approved spend reaches a warning threshold or exceeds the finalized budget, **Notifications & Reminders** alert the Finance Manager and Owner.
  2. Finance Manager assesses variance and either holds discretionary spending or proposes a revised budget for confirmation, announcing the update to the group and logging it in the audit trail.
- **Mid-Trip Re-Planning & Booking Cancellation Flow:**
  1. Triggered by weather, delays, road closures, or cancellations.
  2. Owner unlocks the final itinerary (permission #14); Location Selector proposes adjusted route/stops; Bookings Manager updates or cancels affected bookings (permission #21) and updates the vault.
  3. Owner gives final sign-off on the revised plan; Finance Manager accounts for refunds or extra costs; an announcement notifies the entire group and the audit trail records every change.
- **Partial / Subset Expense Split:**
  - When logging a bill, the submitter selects whether the expense applies to the entire group or a specific subset of members (e.g., separate cabs or dietary orders). Approval verifies the selected participant list before updating individual balances.
- **Safety / Emergency Escalation Flow:**
  1. Any member or authorized role flags an emergency (or authorized role triggers a safety alert via permission #29).
  2. High-priority alert is broadcast to the group with the affected member's latest shared location and nearest mapped **hospitals** and **police stations**.
  3. Owner/managers coordinate response, adjust the route/schedule if required, and log the incident record for safety accountability.
- **Full Trip Cancellation Flow:**
  1. Owner initiates cancellation and posts a restricted announcement.
  2. Bookings Manager cancels reservations and records refund amounts/penalties in the vault.
  3. Finance Manager reconciles deposits, refunds, and non-refundable costs across members, clears pending bills, marks settlements paid, and closes the expense ledger.
  4. Owner archives the trip group with the audit trail preserved.

---

## Rules

Group governance rules enforce clear authority and prevent disruption once a trip is organized.

- **No member can leave without permission of the owner.**
  - Members cannot unilaterally exit a trip group. Any leave request must be reviewed and approved by the Owner to avoid sudden headcount changes that affect shared bookings, room splits, transport seats, or approved budgets.
- **No member can oppose the decision of the manager.**
  - While members can suggest places and vote in polls during the consideration phase, finalized decisions made by assigned managers (Location Selector, Finance Manager, Bookings Manager, or Owner) are binding. Once confirmed, members must follow the decided plan rather than overriding or rejecting it.

---

## Future Scope

Capabilities intentionally deferred beyond the initial core scope:

1. **AI Integration**
   - Planned enhancement for intelligent assistance such as automated itinerary suggestions, budget optimization, smart route recommendations, and personalized food or stay suggestions based on ratings, reviews, and group preferences. Governed by permission #30 once introduced.
