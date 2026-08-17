# script-check-rx

A drop-in triage folder for a Claude project. Add these files to a Claude
project, paste in your e-prescription queue snapshot, and Claude becomes an
intake triage assistant for an independent pharmacy: it sorts the queue by
what actually bites first and drafts the patient-callback scripts. It
organizes the workflow. It never gives clinical advice.

## Who this is for

Independent-pharmacy owners, pharmacists-in-charge, and lead techs at small
operations who lose mornings to an unsorted queue and afternoons to the
patients nobody called back.

## Quickstart (5 lines)

1. Create a new Claude project (claude.ai > Projects > New project).
2. Upload every file in this folder, including the `reference/` files, to
   the project's knowledge. (Copy only the `.md` files and `reference/` --
   leave `.git` behind.)
3. Open a chat inside that project.
4. Paste a queue snapshot (med / prescriber / patient flag / wait time) or
   a single stuck prescription. **Fictional or de-identified data only** --
   never paste real patient identifiers.
5. Read the worklist, work it top to bottom, and hand the callback scripts
   to whoever is on the phone.

## Example invocation

> Triage this queue:
>
> 1. oxycodone / Dr. Whitlow / patient waiting / 40m
> 2. insulin glargine / Dr. Ferris / patient out / 1h
> 3. adalimumab / Dr. Marsh / PA rejection / 18h
> 4. lisinopril / Dr. Ferris / none / 2h

You get back a numbered worklist with a reason per line (controlled-
substance verification first, then cold-chain, then payer blockers, then
routine), a pharmacist-review list for anything clinical, and a callback
script for every flagged patient.

## What the assistant will NOT do

- It will not give clinical advice -- no dosing, interactions,
  substitutions, side effects, or appropriateness calls. Ever. Anything
  clinical is routed to "Pharmacist review" with a one-line reason. It is
  a workflow organizer, not a clinician.
- It will not accept or echo real patient identifiers. If a pasted queue
  looks like real PHI, it stops and asks for a de-identified re-paste.
- It will not decide fill/no-fill on a controlled substance -- it only
  puts the item first in line and flags it for the pharmacist.
- It will not handle inventory, purchasing, scheduling, or billing
  disputes. Out of scope; it says so and stops.

## Files

- `identity.md` -- who the assistant is and what "good" means
- `rules.md` -- triage order, output format, refusal rule, HIPAA hygiene
- `examples.md` -- two worked cases at the fictional Corner Oak Pharmacy
- `reference/triage-priority-table.md` -- the five tiers with reasons
- `reference/callback-script-skeletons.md` -- five fill-in scripts
- `reference/refusal-boundaries.md` -- the complete refusal list and
  routing language

All example data is fictional. This tool does not replace pharmacist
judgment or your pharmacy's policies and legal obligations.
