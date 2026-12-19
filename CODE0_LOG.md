# Code0 Development Log: Mandi Ledger

This file records how I used Code0 (CodeZero AI IDE) while building Mandi Ledger.
For each entry I note what I asked, how it helped, what I checked myself, and what ended up in the repo.

- **Tool:** Code0 (CodeZero AI IDE) in VS Code
- **Agent running inside Code0:** Codex CLI
- **Rule I follow:** I read, run and test everything the agent produces before committing it, and I can explain every file.

---

## Entry 1: Planning the data models and API routes

**Date:** 19 Dec 2026
**Mode used:** Chat (planning only, no code written)

**Task:** Before writing any code, get a plan for the database models and API routes for users, parties (customers/suppliers), transactions with per-party balance, and a dashboard summary.

**Prompt I gave Code0:**
> Project brief for "Mandi Ledger" (MERN, JWT auth, express-validator, Jest + Supertest, folder structure, coding rules). Asked for a short plan of data models and API routes only, with no code yet.

**How it helped:**
- Proposed three collections: User, Party, Transaction.
- Suggested storing money as integer paise to avoid floating-point errors.
- Proposed that balances are never stored; they are calculated from transactions, so the ledger and dashboard cannot disagree.
- Proposed sign rules: sale/purchase increase the balance, payment_received/payment_sent reduce it.
- Listed routes for auth, parties, party transactions and a dashboard summary.
- Confirmed it created or changed no files, as I asked.

**What I verified / decided myself:**
- Checked the balance rules by hand: a Rs 10,000 sale followed by a Rs 4,000 payment leaves Rs 6,000 outstanding.
- Decided: (fill in) payments may exceed the balance (advance payment) / transactions can be deleted / parties cannot change type / stock tracking is out of scope.
- Added to the plan: optional `item` field on transactions, an index on `{ user, party, date }`, and `DELETE /api/transactions/:id`.

**Outcome:** An agreed design, written down before any code. (Add commit link when the models are created.)

**Screenshot:** docs/screenshots/code0-entry1.png

---

## Entry 2: Backend foundation (Express app, DB connection, error handler)

**Date:**
**Mode used:**

**Task:**

**Prompt I gave Code0:**
>

**How it helped:**
-

**What I verified / decided myself:**
- Tests I ran (Postman / Jest / browser):
- Problems I found:
- Changes I made myself:

**Outcome:** (files changed, commit link)

**Screenshot:**

---

## Entry 3: Mongoose models and auth

**Date:**
**Mode used:**

**Task:**

**Prompt I gave Code0:**
>

**How it helped:**
-

**What I verified / decided myself:**
- Tests I ran:
- Problems I found:
- Changes I made myself:

**Outcome:**

**Screenshot:**

---

## Entry 4: Balance calculation (aggregation) and dashboard

**Date:**
**Mode used:**

**Task:**

**Prompt I gave Code0:**
>

**How it helped:**
-

**What I verified / decided myself:**
- Tests I ran:
- Problems I found:
- Changes I made myself:

**Outcome:**

**Screenshot:**

---

## Entry 5: Debugging, tests or refactor

**Date:**
**Mode used:**

**Task:**

**Prompt I gave Code0:**
>

**How it helped:**
-

**What I verified / decided myself:**
- Tests I ran:
- Problems I found:
- Changes I made myself:

**Outcome:**

**Screenshot:**

---

## Summary (fill in at the end)

- Where Code0 helped most:
- Where I had to correct or change its output:
- What I would do differently next time: