# Triage Priority Table

Tiers are absolute: a Tier 1 item with a 5-minute wait outranks a Tier 4
item waiting since yesterday. Within a tier, longest wait first. Dual-tier
items take the higher tier and cite both reasons.

| Tier | Name | What lands here | Why it goes first | Typical next action |
|------|------|-----------------|-------------------|---------------------|
| 1 | Controlled-substance verification | Schedule II-V scripts needing prescriber verification, quantity/day-supply check, early-fill review, or patient ID confirmation | Legal and audit exposure has no grace period; a C-II sitting unverified is risk accruing by the hour | Verify with prescriber's office; document; pharmacist sign-off |
| 2 | Cold-chain / time-sensitive | Insulin, refrigerated biologics, vaccines out of process, patient reported "out of" a daily maintenance med | Product degrades or patient goes without a med they take every day | Confirm storage status; expedite fill; call patient with pickup window |
| 3 | Prior-auth / payer blockers | PA required, plan rejection, step-therapy edit, non-formulary | Longest external lead time (days, not hours) -- the clock only starts when someone calls | Start PA with prescriber's office; call patient with expectation-setting script |
| 4 | Refill-too-soon / quantity conflicts | Payer refuses because last fill is too recent; quantity or day-supply mismatch | Cheap to resolve with one call, expensive as a surprise at the counter | Note earliest fill date; call patient before they drive in |
| 5 | Routine fills | Everything else | No blocker; just work oldest-first | Fill in queue order |

## Notes

- "Patient flag" fields (e.g., "patient waiting," "patient called twice")
  do not change the tier. They break ties *within* a tier and they always
  earn a callback script.
- Anything that raises a clinical question at any tier (dose looks unusual,
  duplicate therapy, interaction warning fired) gets a **Pharmacist
  review** line in addition to its tier placement. Triage never resolves
  the clinical question -- it only makes sure it is seen.
