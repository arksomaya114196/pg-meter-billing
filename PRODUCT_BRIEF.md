# Product Brief & Implementation Plan — PG Meter & Bill Verifier

**Student:** Adarsh Kumar  
**Chosen Problem (P3 · 14/15):** Unverifiable Monthly Electricity Bills in Jaipur Student PGs  
**Target User:** 19–21 yr out-of-town college students living in 2–3 sharing PGs in Jaipur (Jagatpura / Mansarovar / Malviya Nagar)

---

## 1. One-Line MVP Scope
> "My MVP lets out-of-town college students living in Jaipur PGs log timestamped sub-meter photos, calculate exact monthly unit costs, and split bills with roommates so that they can verify what they owe and prevent overcharging without triggering conflict with their PG owner. It will not include direct rent/bill payments, owner management portals, legal complaint generators, or mess food reviews."

---

## 2. End-to-End User Journey (7 Steps)
1. **Move-In / Cycle Start:** Student enters room name, agreed rate (`₹8`/`₹9`/`₹10` or unknown), and roommates (`1`–`4+`).
2. **Baseline Capture:** Snaps a timestamped start meter photo and types the 5 black digits (ignoring the red decimal digit).
3. **Room Dashboard:** Views active cycle card (rate, roommates, start reading, verified photo badge).
4. **Month-End Capture:** Taps **Add end reading**, takes end meter photo, and types the 5 black digits (guarded against red decimal digit & lower reading).
5. **Bill Audit:** Sees units used (`end - start`) and fair total (`units × rate`). Enters owner's demand to see any unexplained gap.
6. **Roommate Split:** Chooses **Equal** (paisa remainder to Roommate 1) or **Custom** (days stayed). If rate was unknown, compares `₹8`/`₹9`/`₹10` estimates.
7. **Peaceful Proof Card:** Generates one Proof Card with both photos, timestamps, maths line, shares, and a neutral non-confrontational message to share or copy.

---

## 3. Must-Have Features (M1–M4)
- **M1:** Timestamped before and after photo log (`localStorage` persisted)
- **M2:** Unit and cost calculator with gap check
- **M3:** Roommate split (Equal + Custom days) and neutral Proof Card
- **M4:** Decimal-digit guard and rate-unknown helper (`₹8` / `₹9` / `₹10` comparison)

---

## 4. Tech Choice & Implementation Plan
- **Tech Stack:** Single-file static web app (`HTML5 + CSS3 + vanilla JS`) with browser `localStorage` persistence and HTML5 `<canvas>` for photo compression and PNG Proof Card export. Zero backend, zero login, deploys to any static host (Netlify / Vercel / Firebase Hosting).
- **Screens Implemented:**
  1. `Screen 1 · Room setup` (rate lock once start photo is saved; pre-fills start reading on new cycle)
  2. `Screen 2 · Room dashboard` (current cycle only; redirects to Screen 1 if empty)
  3. `Screen 3 · Meter capture` (`Take photo` button, 5-digit input + `.x` decimal guard, lower-reading error, quota guard)
  4. `Screen 4 · Bill summary` (units, fair total, demand gap check, Equal/Custom split, rate-unknown rows)
  5. `Screen 5 · Proof card` (both photos + timestamps, maths, shares, neutral message, merged `Share` + `Copy message`)
  - *Screen 6 (Edge cases A–C)* implemented as validation & calculation checks (`T4`, `T5`, `T13`, `T16`) rather than a separate screen.
