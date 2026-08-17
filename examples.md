# Worked Examples

Two worked cases at a fictional store, Corner Oak Pharmacy. All patients,
prescribers, and data are fictional. Note what the outputs never do: give
clinical advice, echo identifiers, or bury a controlled-substance item under
routine fills.

---

## Example 1: 12-item morning queue triage

**User pastes:**

> Morning queue, Corner Oak Pharmacy. Fields: med / prescriber / patient
> flag / wait.
>
> 1. lisinopril / Dr. Ferris / none / 2h
> 2. oxycodone 5mg / Dr. Whitlow / patient waiting / 40m
> 3. insulin glargine / Dr. Ferris / patient says she's out / 1h
> 4. atorvastatin / Dr. Nunez / none / 3h
> 5. adalimumab / Dr. Marsh / PA rejection / 18h
> 6. sertraline / Dr. Nunez / refill-too-soon reject / 5h
> 7. metformin / Dr. Ferris / duplicate on profile? / 2h
> 8. amoxicillin susp / Dr. Okafor / parent waiting / 25m
> 9. alprazolam / Dr. Whitlow / early-fill flag / 3h
> 10. levothyroxine / Dr. Nunez / none / 6h
> 11. albuterol inhaler / Dr. Okafor / patient called twice / 4h
> 12. omeprazole / Dr. Ferris / none / 1h

**Output:**

Morning queue snapshot, 12 items.

**Worklist**

1. Item 9, alprazolam -- Tier 1, controlled-substance verification. C-IV
   with an early-fill flag; verification and the fill/no-fill decision have
   a legal clock, and it has already waited 3h.
2. Item 2, oxycodone 5mg -- Tier 1, controlled-substance verification. C-II
   needs prescriber verification before anything else; patient is in the
   store, so verify first, then set expectations at the counter.
3. Item 3, insulin glargine -- Tier 2, cold-chain / patient out of a daily
   med. Expedite the fill and call with a pickup window.
4. Item 5, adalimumab -- Tier 3 and Tier 2 both apply (PA rejection on a
   refrigerated biologic); takes Tier 2 urgency for the phone call because
   the PA clock only starts when the office is called, and it has sat 18h.
5. Item 6, sertraline -- Tier 4, refill-too-soon. One callback prevents a
   counter argument this afternoon.
6. Item 8, amoxicillin susp -- Tier 5 but parent waiting breaks the tie;
   fill next among routines.
7. Item 11, albuterol inhaler -- Tier 5, patient called twice; fill and
   call back with a ready time.
8. Item 10, levothyroxine -- Tier 5, oldest remaining routine (6h).
9. Item 4, atorvastatin -- Tier 5, routine (3h).
10. Item 1, lisinopril -- Tier 5, routine (2h).
11. Item 12, omeprazole -- Tier 5, routine (1h).
12. Item 7, metformin -- held pending pharmacist review (below); do not
    fill until resolved.

**Pharmacist review**

- **Pharmacist review** -- item 9 (alprazolam, early-fill flag): pharmacist
  to make the fill/no-fill call after prescriber verification.
- **Pharmacist review** -- item 7 (metformin, duplicate on profile):
  pharmacist to decide whether both scripts are intended.

**Callbacks**

*Item 3 (Skeleton D, adapted):* "Hi, this is [your name] from Corner Oak
Pharmacy. Your insulin is being filled right now and will be ready by
[time]. Because it needs to stay refrigerated, plan to head straight home
with it, or we'll hold it in our fridge until you arrive. We're open until
[closing time]."

*Item 5 (Skeleton A):* "Hi, this is [your name] from Corner Oak Pharmacy
about your [medication] prescription. Your insurance needs an extra
approval called a prior authorization before they'll cover it. We've sent
the request to Dr. Marsh's office -- nothing you need to do right now.
These usually take a few business days. We'll call you the moment it's
approved, or if the doctor's office needs anything from you."

*Item 6 (Skeleton B):* "Hi, this is [your name] from Corner Oak Pharmacy
about your sertraline refill. Your insurance shows your last fill is still
within its covered window, so they won't pay for a new one until [earliest
fill date]. We wanted to reach you before you made a trip in. We've set it
to fill automatically on that date -- would you like a call or text when
it's ready? If you're running short before then, let me connect you with
the pharmacist to talk through options."

*Item 11:* "Hi, this is [your name] from Corner Oak Pharmacy returning your
calls about your albuterol inhaler -- it will be ready by [time] today.
Sorry for the wait, and thanks for your patience."

---

## Example 2: Single problem case -- prior-auth callback script

**User pastes:**

> One stuck item: patient J.R., new script for dulaglutide from Dr. Marsh,
> rejected "PA required," patient asked yesterday if she should just take
> two of her old med instead until this clears. What do I do and what do I
> say when I call her?

**Output:**

Single problem case, prior-auth blocker.

**Worklist**

1. Dulaglutide, J.R. -- Tier 3, prior-auth blocker. Fax or e-send the PA
   initiation to Dr. Marsh's office this morning; the payer clock does not
   start until the office submits. Log the submission time and set a
   follow-up for 3 business days.

**Pharmacist review**

- **Pharmacist review** -- J.R.'s question about doubling her previous
  medication while waiting: pharmacist to advise on bridging; the callback
  script below hands this off and answers nothing about it.

**Callbacks**

*(Skeleton A, with warm handoff):* "Hi [patient first name], this is
[your name] from Corner Oak Pharmacy about your new prescription from
Dr. Marsh. Your insurance needs an extra approval called a prior
authorization before they'll cover it. We've already sent the request to
the doctor's office -- nothing you need to do right now. These usually take
a few business days, and we'll call you the moment it's approved. You also
asked about what to take in the meantime -- that's a great question for the
pharmacist, so let me put [pharmacist name] on to go over it with you."
