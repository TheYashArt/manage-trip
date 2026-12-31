# Shared Trip & Itinerary Planner — Project Plan

A collaborative web application where friends can plan multi-day routes together—managing itinerary stops, shared packing checklists, and fuel/stay expense splits in real time.

---

## 1. Tech Stack

| Layer | Technology | Role in This Project |
| :--- | :--- | :--- |
| **Frontend** | React.js (Vite) + Tailwind CSS | Fast, dark-mode, mobile-friendly UI with optimistic updates. |
| **Backend API** | Python + FastAPI | REST endpoints, Pydantic validation, role-based access control, and settlement math. |
| **Cloud Database** | Supabase (PostgreSQL) | Managed relational DB with `trip_members` many-to-many links and `ON DELETE CASCADE`. |
| **Auth & Live Sync** | Supabase Auth + Realtime | JWT-based signup/login and live Postgres change subscriptions across browsers. |
| **ORM / DB Client** | SQLAlchemy (or `supabase-py`) | Database queries and atomic transactions for expenses and splits. |
| **Hosting (Deploy)** | Vercel (Frontend) + Render/Railway (Backend) | Free/low-cost deployment with automatic GitHub CI/CD. |

---

## 2. Feature List (MVP)

### A. Authentication & User Profiles
* Email/Password (or Google) sign up and login via Supabase Auth.
* Automatic profile mirroring from `auth.users` into a public `users` table.
* Protected frontend routes and JWT verification on all backend endpoints.

### B. Trips, Invites & Multi-User Permissions
* Create a trip with title, start/end dates, and route notes.
* Generate a unique, copyable `invite_code` so friends can join.
* Role-based access via the `trip_members` join table:
  * **`owner`:** Full control, can manage member roles and delete the trip.
  * **`editor`:** Can add, edit, reorder, and delete stops, checklists, and expenses.
  * **`viewer`:** Read-only access to the trip workspace.

### C. Day-by-Day Itinerary Planner
* Add, edit, and delete stops grouped by `day_number`.
* Categorize stops (*Fuel*, *Stay*, *Food*, *Scenic*) with planned arrival times and notes.
* Reorder stops within or across days via `order_index`.

### D. Shared Packing & Prep Checklists
* Add, edit, and delete checklist items grouped by category (*Gear*, *Docs*, *First Aid*, etc.).
* Optionally assign items to specific trip members (`assigned_to`).
* **Optimistic UI toggling:** Checkboxes flip immediately in React state and only roll back with an error toast if the API request fails.

### E. Expense Splits & Settlement Engine
* Log shared expenses with total amount, payer (`paid_by`), category (*Fuel*, *Stay*, *Food*, *Other*), and description.
* Split equally among selected members or with custom exact amounts (`expense_splits`).
* Auto-calculate each member's net balance and the minimum list of *"Who Pays Whom"* transfers using `Decimal` math (avoiding floating-point rounding errors).

### F. Live Real-Time Sync
* Changes to stops, checklists, and expenses broadcast live via Supabase Realtime so everyone viewing the same trip sees updates within a second—no manual refresh required.

> **Out of scope for MVP (v2 ideas):** Map routing/turn-by-turn navigation, in-app chat, photo galleries, and payment gateways.

---

## 3. Database Schema Overview (PostgreSQL / Supabase)

* `users`: `id`, `name`, `email`, `avatar_url`
* `trips`: `id`, `title`, `start_date`, `end_date`, `invite_code` (unique), `created_by`
* `trip_members`: `id`, `trip_id`, `user_id`, `role` (`owner` | `editor` | `viewer`), `joined_at` — `UNIQUE(trip_id, user_id)`
* `itinerary_stops`: `id`, `trip_id`, `day_number`, `order_index`, `title`, `category`, `planned_time`, `notes`
* `checklist_items`: `id`, `trip_id`, `label`, `category`, `is_checked`, `assigned_to`
* `expenses`: `id`, `trip_id`, `paid_by`, `amount` (`NUMERIC(10,2)`), `category`, `description`, `created_at`
* `expense_splits`: `id`, `expense_id`, `user_id`, `share_amount` (`NUMERIC(10,2)`)

---

## 4. Development Roadmap (~3 Weeks)

| Phase | Timeline | Key Tasks | Milestone / Verification |
| :--- | :--- | :--- | :--- |
| **Phase 1: Setup, DB & Auth** | Days 1–3 | Create Supabase project, run SQL for all 7 tables, add `auth.users` trigger, scaffold FastAPI + CORS + JWT middleware, set up Vite + React login page. | Sign up two users (A & B); hit a protected `GET /api/me` route in FastAPI `/docs` with User A's JWT. |
| **Phase 2: Trips & Permissions** | Days 4–6 | Build `POST /api/trips`, `GET /api/trips`, `POST /api/trips/join`, member role endpoints, and `require_trip_role()` FastAPI dependency. Build React Dashboard, Create/Join modals, and tabbed `TripDetail` shell. | User A creates a trip; User B joins with invite code and receives `403 Forbidden` on `owner`-only endpoints. |
| **Phase 3: Itinerary & Checklists** | Days 7–10 | Build CRUD + reorder endpoints for `itinerary_stops` and CRUD + toggle for `checklist_items`. Build `ItineraryTab` (day-grouped, color-coded) and `ChecklistTab` (category-grouped with optimistic UI). | Add 3 days of stops and 5 checklist items; refresh the browser and confirm order and checked states persist. |
| **Phase 4: Expenses & Settlement** | Days 11–14 | Write `services/settlement.py` using `Decimal`, transactional `POST /api/trips/{trip_id}/expenses`, and `GET /settlement`. Build `ExpensesTab` with add-expense modal, balance cards, and transfer list. | Log a ₹1,200 fuel bill (User A) and ₹600 food bill (User B) split 3 ways; verify minimum transfers sum to zero. |
| **Phase 5: Realtime & UX Polish** | Days 15–17 | Enable Supabase Realtime on `itinerary_stops`, `checklist_items`, and `expenses`. Build `useTripRealtime(tripId)` hook with `INSERT` deduplication. Add loading skeletons, empty states, toasts, and mobile responsiveness. | Open the same trip in two browsers; toggle a packing item in one and see it update live in the other. |
| **Phase 6: Deploy & Smoke Test** | Days 18–20 | Deploy FastAPI to Render/Railway (update production `CORSMiddleware` origins) and React to Vercel with env vars. | Complete a full end-to-end test on mobile data across two devices. |

---

## 5. Next Steps
1. Kick off **Phase 1** by creating a Supabase project and running the PostgreSQL schema SQL (tables, foreign keys, `ON DELETE CASCADE`, and `auth.users` trigger).
2. Scaffold the FastAPI backend (`main.py`, `auth.py`, `config.py`) and verify JWT authentication in `/docs`.
3. Initialize the Vite + React frontend with Supabase Auth.