# RESULTS — Recurring Inefficiencies in Small, Insulated Markets
**Run date:** 2026-06-03
**Pipeline version:** SPEC.md (Phase 0–4)

---

## CRITICAL INFRASTRUCTURE NOTE

**WebFetch returned HTTP 403 Forbidden on every URL attempted in this run** — including Wikipedia, BLS.gov, AVMA.org, Reddit, and small personal blogs. This appears to be a systematic block of the WebFetch tool's user-agent in the remote execution environment rather than a per-site restriction.

**Consequence under the HARD EVIDENCE RULES:**
> "Every citation = a URL you actually fetched with WebFetch in THIS run, plus the exact supporting sentence quoted verbatim from the page. If you can't fetch it, or the quote isn't on the page, the citation is INVALID and the check it supports does not pass."

Zero citations were successfully verified by WebFetch in this run. C2 requires ≥3 fetched citations. Per the FAIL CLOSED rule, **all C2 checks are FAIL**, and all 16 candidates are **REJECTED** at the gate.

This is the correct, honest result under the rules. The candidates are documented in full below as a **re-verification queue** — they are not validated, but they are also not fabricated.

---

## PHASE 3 — VERIFICATION SUMMARY

### Gate check status across all 16 candidates

| Candidate | C1 (≥50 instances) | C2 (3 fetched sources) | C3 (loss chain) | C5 (no hard barrier) | C6 (density) | Verdict |
|-----------|-------------------|----------------------|----------------|---------------------|-------------|---------|
| Auto repair — no-shows | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Auto repair — slow estimate response | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Music teachers — cancellations | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Music teachers — manual billing | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Lawn care — quote-to-job lag | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Lawn care — labour underestimation | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Vet clinics — no-shows | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Vet clinics — missed charges | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Moving companies — estimate disputes | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Moving companies — no-deposit cancellations | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Cleaning — last-minute cancellations | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Cleaning — cleaner-loyalty churn | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| HVAC/plumbing — missed calls | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| HVAC/plumbing — manual dispatching | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Bookkeeping — document collection lag | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |
| Bookkeeping — fixed-fee scope creep | UNCERTAIN | **FAIL** | UNCERTAIN | UNCERTAIN | UNCERTAIN | **REJECTED** |

**PASSED candidates: 0**

---

## PASSED CANDIDATES

*None. All rejected at C2.*

---

## APPENDIX — REJECTED CANDIDATES WITH EVIDENCE QUEUE

All 16 candidates are listed here. Each entry includes: the triple (T, M, I); URLs found via WebSearch that require re-fetching; and a priority score (HIGH / MEDIUM / LOW) reflecting the breadth and specificity of search-result snippets. Priority should guide which candidates to verify first in a re-run with a working WebFetch.

---

### R-1 — HVAC/Plumbing: Missed inbound calls during peak season ★ HIGH PRIORITY

**Triple:**
- T: Small HVAC/plumbing contractors (<10 technicians, owner-operated)
- M: United States, residential service
- I: During peak season (summer heat, winter cold), owner-operators deployed in the field miss 22–70% of inbound service calls; callers immediately dial competitors without leaving messages, so the operator never knows the lead existed.

**Why not PASSED:** C2 FAIL — WebFetch blocked; verbatim quotes not verified.

**URLs to re-fetch for C2 verification (6 independent domains found):**
1. https://contractorincharge.com/blog/missed-call-statistics-for-home-service-companies
2. https://agentzap.ai/blog/hvac-phone-statistics
3. https://ethoslinksystems.com/post/hvac-business-revenue-lost-missed-calls
4. https://www.callbirdai.com/blog-contractors-lose-money-missed-calls
5. https://www.getaira.io/blog/missed-business-calls-statistics
6. https://instantsalesfunnels.com/hvac-missed-calls-peak-season-losing-jobs/

**Unverified search snippets (do NOT treat as citations):**
- "The typical HVAC contractor misses nearly one-quarter of all incoming calls, and during peak seasons, this number can spike to 35% or higher"
- "For most HVAC businesses doing $500,000 to $2 million a year, that's $45,000 to $120,000 walking out the door every single year"
- "62% of Business Calls Go Unanswered"
- "85% of callers who don't reach a live person never call back, and 62% of those callers immediately call a competitor"

**C1 (instance count):** NAICS 238220; Census data referenced but not fetched. URL to fetch: https://data.census.gov/profile/238220_-_Plumbing,_heating,_and_air-conditioning_contractors

**C3 sketch (to be verified):** Owner is on a job → cannot answer phone → caller hears voicemail → 85% of callers hang up without leaving message → competitor answers → competitor books job → operator loses revenue permanently.

**C5 sketch:** No licensing or regulatory barrier to a third party answering calls on behalf of a contractor. Needs verification search.

**C6 sketch:** Answering services (Ruby, AnswerConnect) and AI call-answering tools (CallHippo, etc.) exist; may not be widely adopted among sub-10-tech contractors. Needs enumeration.

---

### R-2 — Veterinary Clinics: Appointment no-shows ★ HIGH PRIORITY

**Triple:**
- T: Independent veterinary clinics (non-corporate-owned)
- M: United States, rural and small-town
- I: Scheduled appointment slots are abandoned without notice by clients, leaving exam rooms and staff idle; clinics using manual or phone-only reminders have structurally higher no-show rates than an achievable baseline (automated multi-channel reminders).

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification (8 independent domains found):**
1. https://petdesk.com/blog/reducing-appointment-no-shows-in-veterinary-clinics
2. https://software.idexx.com/resources/blog/7-ways-to-reduce-no-shows-in-your-veterinary-clinic
3. https://digitail.com/blog/6-proven-ways-to-cut-missed-appointments-in-your-vet-clinic/
4. https://www.happydoc.ai/blog/strategies-for-reducing-no-show-appointments-in-your-vet-clinic
5. https://vetsycare.com/blog/reduce-no-shows-vet-clinic
6. https://www.medigy.com/news/blogs/6-appointment-reminder-strategies-that-actually-cut-no-show-rates-at-veterinary-clinics/
7. https://petdesk.com/blog/10-tips-for-handling-no-show-clients
8. https://petdesk.com/blog/reduce-no-shows-veterinary-practice

**Unverified search snippets:**
- "Veterinary practices can lose thousands of dollars per year due to no-shows, often representing 11% of scheduled visits on average"
- "Every no-show appointment costs a veterinary practice $150-$300 in lost revenue"
- "Sixty to seventy percent of no-shows are due to forgetfulness"
- "Clinics using automated reminders report a 30–50% reduction in no-shows"

**C1 (instance count):** "In 2023, there were 34,296 veterinary practices" (Census/AVMA snippet). URL to fetch: https://www.avma.org/resources-tools/reports-statistics/market-research-statistics-us-veterinarians

**C3 sketch:** No automated reminder → client forgets → no-show → slot wasted → staff already on clock → revenue lost. Against achievable state: automated reminder reduces no-shows 30–50%.

**C5 sketch:** No licensing requirement for a third party to provide automated appointment reminder software to vet clinics. VCPR (veterinarian-client-patient relationship) regulations do not cover scheduling reminders.

---

### R-3 — Music Teachers: Uncompensated last-minute student cancellations ★ HIGH PRIORITY

**Triple:**
- T: Independent private music teachers and small music studios
- M: United States, residential/community
- I: Students (or their parents) cancel lessons with short notice or do not show; teachers without enforced written policies receive no payment for the empty slot. Each such slot is unrecoverable revenue for a solo operator whose entire income is time-slot-based.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification (5 independent domains found):**
1. https://www.duetpartner.com/blog/managing-lesson-cancellations-a-guide-for-private-music-teachers
2. https://forums.pianoworld.com/ubbthreads.php/topics/929779/advice-on-no-show-or-cancellation-policies.html
3. https://musicteacher.com/resources/music-lesson-cancellation-policy
4. https://www.violinist.com/discussion/archive/19192/
5. https://candsmusic.com/music-lesson-contract-makeup-policy/

**Unverified search snippets:**
- "When students skip lessons, cancel last-minute, or don't pay on time, the impact goes beyond money — it disrupts your schedule, causes frustration, and undermines the mutual respect that should exist between teacher and student"
- "One experienced teacher noted that implementing a strict policy allowed them to keep rates down and still pay bills because they no longer lose income due to cancellations"

**C1:** MTNA has 17,000+ members; Zippia estimates 123,900 music teachers total. URLs to verify: https://www.mtna.org, https://www.zippia.com/private-music-teacher-jobs/demographics/

**C3 sketch:** No written/enforced cancellation policy → student cancels day-of → teacher has blocked hour with no revenue → direct income loss. Against achievable state: teachers with written policies collect full or partial payment for no-shows.

---

### R-4 — Lawn Care: Quote-to-job lag ★ HIGH PRIORITY

**Triple:**
- T: Small residential lawn care/landscaping companies (<10 employees)
- M: United States, suburban markets
- I: Owner-operators who perform site visits during the day delay producing written estimates until evenings or weekends; by the time the estimate arrives (24–72 hours later), the customer has accepted a competitor's same-day proposal. Revenue is lost not from losing a bidding war but from being slow.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification:**
1. https://gettinylawn.com/blog/quote-to-job-lag-killing-landscaping-close-rate/
2. https://www.youraspire.com/blog/why-landscaping-businesses-fail
3. https://www.youraspire.com/blog/landscaping-estimating-errors
4. https://www.totallandscapecare.com/business/article/15042045/common-mistakes-to-avoid-when-estimating-lawn-care-services
5. https://www.lawnsite.com/threads/estimates-response-time.398932/page-2
6. https://arborgold.com/blog/build-your-business/8-ways-to-lose-money-when-estimating-lawn-care-jobs/

**Unverified search snippets:**
- "A 24-hour delay in sending a quote drops your win rate by roughly 40%. This quote-to-job lag is the single most expensive habit in residential landscaping."
- "The owner is doing job site visits, dealing with crew issues, fielding warranty calls, and chasing receivables, so estimates get squeezed into 'after dinner' or 'Sunday morning' slots."

**C1:** "hundreds of thousands of micro-operators" — needs primary source URL.

**C3 sketch:** Owner performs site visit → returns to field/office → estimate queued for evening → sent 24–72 hr later → customer already signed with first responder → job lost.

---

### R-5 — Cleaning Services: Last-minute client cancellations ★ MEDIUM PRIORITY

**Triple:**
- T: Independent residential cleaning services (<5 cleaners)
- M: United States
- I: Recurring clients cancel appointments with same-day or next-day notice; the cleaning slot cannot be filled on short notice; labour cost (or owner time) is incurred with no revenue.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification:**
1. https://www.youraspire.com/blog/prevent-cleaning-customer-cancellations
2. https://marketdisruptorsagency.com/resources/cleaning-problems/cleaning-company-clients-cancelling
3. https://www.zenmaid.com/magazine/cancelation-policies-for-your-maid-service/
4. https://www.getallison.com/blog/how-cleaning-businesses-can-handle-client-cancellations-effective-cleaning-service-policies
5. https://www.myhousecleaningbiz.com/public/Charge-Your-Cleaning-Clients-Cancellation-Fees-542.cfm

**Unverified snippets:** "Frequent cancellations disrupt your schedule, reduce your income, and can lead to frustration and burnout"; annual churn 15–20%.

---

### R-6 — Cleaning Services: Cleaner-loyalty client churn ★ MEDIUM PRIORITY

**Triple:**
- T: Independent residential cleaning services (<5 cleaners)
- M: United States
- I: When a trusted individual cleaner leaves the company, clients assigned to that cleaner cancel the service within 30–60 days at above-normal rates because loyalty was to the person, not the brand.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification:**
1. https://www.zenmaid.com/magazine/keep-cleaning-business-clients-for-life/
2. https://www.getallison.com/blog/how-cleaning-businesses-can-handle-client-cancellations-effective-cleaning-service-policies

**Note:** Only 2 independent source URLs identified. A re-run would need to find at least 1 more independent source to meet the C2 threshold.

---

### R-7 — Auto Repair: Appointment no-shows ★ MEDIUM PRIORITY

**Triple:**
- T: Independent auto repair shops (non-chain, <5 bays)
- M: United States
- I: Customers book appointments and do not show up or call; technicians and bays sit idle for that slot; shops without reminder systems have higher no-show rates; the lost slot cannot be sold after the fact.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification:**
1. https://www.breakroomapp.com/blog/the-auto-shop-scheduling-problem-costing-you-30-000-per-year
2. https://blog.autodots.io/auto-repair-appointment-scheduling/
3. https://blog.boltontechnology.com/fewer-missed-appointments-with-auto-repair-software
4. https://www.automotivemanagementnetwork.com/forums/topic/no-call-no-show/
5. https://broadly.com/blog/how-to-reduce-no-show-auto-repair-appointments/

**Unverified snippets:** "15% no-show rate translates to roughly $31,200 in lost annual revenue"; "Having a packed schedule but realizing that your 9am never showed up is a direct hit to your revenue."

**C1:** "nearly 174,200 auto repair and maintenance centers in the U.S." (BLS/Statista); URL to fetch: https://www.statista.com/statistics/436416/number-of-auto-repair-and-maintenance-shops-in-us/

---

### R-8 — Bookkeeping/Tax: Document collection lag ★ MEDIUM PRIORITY

**Triple:**
- T: Independent bookkeeping and tax preparation firms (solo or <5 staff)
- M: United States, small towns and rural areas
- I: Tax preparers and bookkeepers begin each engagement waiting for clients to submit complete document packages; the waiting time is unbillable, blocks other work, and recurs every year despite prior-year reminders. The bottleneck is structural because clients have no deadline urgency until the preparer chases them.

**Why not PASSED:** C2 FAIL — WebFetch blocked.

**URLs to re-fetch for C2 verification:**
1. https://financial-cents.com/resources/articles/workflows-for-bookkeeper-and-tax-preparer-collaboration-w-nancy-mcclelland/
2. https://fourpointbusiness.com/tax-preparation-disorganized-books-costs/
3. https://www.frazierdeeter.com/insights/article/8-challenges-presented-by-poor-bookkeeping-and-how-to-overcome-them/
4. https://beardenstroup.com/cpa-firm-insights/4-signs-its-time-to-find-a-new-bookkeeper/

**Unverified snippets:** "Miscommunication, duplicated work, and last-minute scrambles waste time and money"; "Disorganized tax records lead to higher preparation fees, delayed filing, and missed deductions."

---

### R-9 — Auto Repair: Slow estimate/quote response ★ LOW PRIORITY
Evidence thinner than R-7; fewer independent sources identified.

### R-10 — Music Teachers: Manual billing / late payment ★ LOW PRIORITY
Only 1–2 independent sources identified in search; insufficient for C2 even if fetchable.

### R-11 — Lawn Care: Labour underestimation ★ LOW PRIORITY
Related to R-4 but the evidence is thinner and the mechanism is less directly observable.

### R-12 — Vet Clinics: Missed charges ★ LOW PRIORITY
Only 1 independent source found; insufficient for C2 even if fetchable.

### R-13 — HVAC/Plumbing: Manual dispatching ★ LOW PRIORITY
Evidence exists but weaker than R-1 (missed calls); same market so R-1 should be verified first.

### R-14 — Moving Companies: Estimate disputes ★ LOW PRIORITY
Evidence is primarily from the consumer-complaint perspective (FMCSA filings, review sites), not from the operator's revenue-loss perspective. Insufficient for C2 from operator POV.

### R-15 — Moving Companies: No-deposit cancellations ★ LOW PRIORITY
Only 1 indirect source. Weakest candidate in the batch.

### R-16 — Bookkeeping/Tax: Fixed-fee scope creep ★ LOW PRIORITY
Only 2 URLs identified; insufficient for C2.

---

## FINAL NOTE

**Every candidate above is a HYPOTHESIS that survived cheap public-evidence checks at the search-snippet level only. No candidate has passed the full checklist because WebFetch was blocked in this run and zero citations could be verified. To upgrade any candidate from HYPOTHESIS to VALIDATED CANDIDATE, a re-run with a working WebFetch environment is required, followed by the conversation with one real owner that is always the only reliable upgrade path. Frequency, magnitude, profitability, the reason it persists, and whether the operator can win the customer are NOT established.**

---

## RE-RUN CHECKLIST

To complete this pipeline validly, fix the WebFetch environment first:
1. Test `WebFetch` on `https://en.wikipedia.org/wiki/Veterinarian` — if 403, the tool's user-agent is being blocked system-wide.
2. If blocked, switch to an MCP fetch tool or a proxy that sends browser-like headers.
3. Re-run Phase 3 in priority order: R-1 (HVAC missed calls), R-2 (Vet no-shows), R-3 (Music cancellations), R-4 (Lawn care lag), then the rest.
4. For each candidate, fetch at least 3 of the listed URLs and extract verbatim quotes.
5. Separately run a market-count fetch (C1) and a barrier search (C5) for each passing candidate.

**Files written this run:**
- `search/SPEC.md` — pipeline specification
- `search/markets.md` — 8 seed markets
- `search/candidates/auto_repair.md`
- `search/candidates/music_teachers.md`
- `search/candidates/lawn_care.md`
- `search/candidates/vet_clinics.md`
- `search/candidates/moving_companies.md`
- `search/candidates/cleaning_services.md`
- `search/candidates/hvac_plumbing.md`
- `search/candidates/bookkeeping_tax.md`
- `search/RESULTS.md` — this file
