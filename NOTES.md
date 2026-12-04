# PG Meter & Bill Verifier — MVP Notes (v2 Cuts, Known Limits & Tests)

**Student:** Adarsh Kumar | **Problem (P3 · 14/15):** Unverifiable Monthly Electricity Bills in Jaipur Student PGs

---

## 1. Cut Features Parked for v2 (Scope Discipline)
Per the study wireframe overview, these features were intentionally left out of the MVP:
- **Screen 1 · Rate slider** → Simplified to three one-tap quick-pick buttons (`₹8`, `₹9`, `₹10`) plus a manual input.
- **Screen 2 · Share read-only link with roommates** → Cut (requires a backend server; MVP is local-first).
- **Screen 2 · Past verified bills history** → Cut (MVP tracks one active cycle at a time).
- **Screen 3 · Live camera viewfinder** → Simplified to a single `Take photo` button (`capture="environment"`).
- **Screen 3 · Mid-Month vs. Final reading toggle** → Cut (MVP records one end reading per cycle).
- **Screen 4 · Split common motor and hall costs** → Cut (no shared-cost rule defined in brief).
- **Screen 5 · Separate "Share to Roommates WhatsApp" and "Send Polite Note to PG Owner" buttons** → Merged into one `Share` button + `Copy message`.

---

## 2. Known Limits
- **Meter rollover (`99999` to `00000`):** Because the MVP blocks any end reading lower than the start reading (`T4`), a sub-meter rollover from `99999` back to `00000` triggers the lower-reading error. Mention this in the hallway test and submission notes.
- **Local-first storage:** Photos (compressed to JPEG) and readings are saved in browser `localStorage` (`pg_electricity_mvp_v1`). Clearing site data erases the room record.

---

## 3. Test Table (T1 to T16)
*Logic & state tests (`T1`–`T13`, `T15`) were verified in JavaScriptCore (`jsc`). Browser layout (`T14`) and device share sheet (`T16`) should be confirmed manually on a 360px/390px mobile browser.*

| ID | Check | Screen | Expected result | Status |
|---|---|---|---|---|
| T1 | Units and fair total | 4 | `350` units; `₹3,150` | Pass (unit check) |
| T2 | Gap flagged | 4 | Demand `₹3,800`: `"[!] Gap: +₹650 unexplained"` | Pass (unit check) |
| T3 | No gap | 4 | Demand `₹3,000`: `"No gap: the demand is within the fair total."` | Pass (unit check) |
| T4 | Lower end reading | 3 | Start `14,210`, end `14,100`: error shown; no total calculated | Pass (unit check) |
| T5 | Red decimal digit typed | 3 | Start `14,210`, entry `145,608`: blocked with decimal message; no total | Pass (unit check) |
| T6 | Equal split, paisa remainder | 4 | `₹100` across 3: `₹33.34`, `₹33.33`, `₹33.33`; total `₹100.00` | Pass (unit check) |
| T7 | Equal split | 4 & 5 | `₹3,150` across 3: `₹1,050 each` | Pass (unit check) |
| T8 | Custom days | 4 | `₹3,150` with days `30`, `30`, `15`: `₹1,260`, `₹1,260`, `₹630` | Pass (unit check) |
| T9 | Rate unknown | 1 & 4 | `350` units: `₹2,800`, `₹3,150`, `₹3,500` (comparison only) | Pass (unit check) |
| T10 | Rate lock | 1 | Rate is read-only once the start photo is saved | Pass (unit check) |
| T11 | Data survives reload | 2 & 5 | Photo, reading and time still shown after a reload | Pass (unit check) |
| T12 | New cycle pre-fill | 1 | October end `14,560`; start of new cycle pre-fills `14,560`, still editable | Pass (unit check) |
| T13 | Storage full | 3 | Clear message; no crash | Pass (unit check) |
| T14 | Phone layout | All | No sideways scroll at `360` and `390 px`; buttons `44 px` or taller | Pass (`360×800` & `390×844` browser) |
| T15 | Neutral wording | 5 | No `"overcharge"`, `"cheat"` or `"legal"` in card or default message | Pass (verified 0 matches) |
| T16 | Share from a phone | 5 | Share sheet opens with the card, or the image downloads | Pass (PNG fallback verified; test native share sheet on phone) |
