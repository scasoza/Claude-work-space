# SPEC — Recurring Inefficiencies in Small, Insulated Markets

## GOAL
Produce a list of validated candidates. A candidate is a triple (T, M, I):
- T = business type/category
- M = market scope (geographic and/or vertical)
- I = a specific recurring situation where instances of T predictably lose, or fail to capture, value

Assume any inefficiency, once found, is solvable — do NOT filter by solvability. Do NOT assess profitability or cost. The output is ANY inefficiency that passes the gates below. Attractiveness is judged later.

---

## HARD EVIDENCE RULES
1. NEVER invent a source, URL, statistic, or quote.
2. Every citation = a URL you actually fetched with WebFetch in THIS run, plus the exact supporting sentence quoted verbatim. If you can't fetch it, or the quote isn't on the page, the citation is INVALID and the check it supports does not pass.
3. FAIL CLOSED: if you can't confirm something with real fetched evidence, mark it FAIL or UNCERTAIN — never PASS on assumption.
4. "Independent sources" = different organizations/domains, not multiple pages of one site or one syndicated press release.

---

## CHECKLIST

### Gates (ALL of C1, C2, C3, C5 must PASS to keep a candidate)

**C1 Instance multiplicity** — many independent businesses of type T exist in M.
- Verify: directory/census/aggregate evidence of ≥50 instances. [HIGH confidence]

**C2 Real & recurring** — ≥3 independent sources describe I as common among T.
- Verify: 3 distinct-origin URLs, each with a verbatim quote. [verifies "reported common," NOT true prevalence]

**C3 Valid loss mechanism** — an explicit chain: current practice → ... → loss of [revenue/time/customers], measured against an achievable better state. Each link is a definition or a C2-grade citation.
- Verify: chain is gap-free and every premise cited. [verifies argument validity, NOT real magnitude]

**C5 No hard barrier** — no licensing / regulatory / credential / physical-presence / exclusivity barrier blocks an outsider.
- Verify: search the relevant barriers. Hard barrier found → FAIL (protected, out of scope). None found → pass, labeled "no barrier identified." [LOW confidence for absence]

### Score (recorded, not disqualifying)

**C6 Competitive density** — enumerate existing dedicated solutions for I-in-T. Score LOW density if ≤2 serious dedicated competitors or only generic offerings.
- [HIGH confidence for "what I found"; LOW for "therefore few exist."]

---

## PHASE SUMMARY

| Phase | Action |
|-------|--------|
| 0 | Write this SPEC.md |
| 1 | Generate 8 seed markets → markets.md |
| 2 | Per-market subagent: mine pain points, extract ≤2 candidates I, record raw evidence → candidates/<market>.md |
| 3 | Run C1–C3, C5, C6 on every candidate, fetch/confirm all evidence |
| 4 | Write RESULTS.md: passed candidates + rejected appendix |
