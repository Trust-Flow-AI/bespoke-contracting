<!-- Lifecycle: RECORD · what Tyler asked for on 2026-10-18 · build spec for the estimate-booking funnel (card #3) -->
# Tyler's booking-funnel spec — from his 2026-10-18 email

Source: Tyler Coffey → David, cc Eli, "Re: Quick question about the website setup", 2026-10-18 12:11 AM CT (msg `1a14d6c4c312a80a`; mailroom row in `01-client/email/INDEX.md`, raw on the Optiplex). Answers the two questions David asked on 2026-10-16 (msg `1a145bc6ebbc6f20`, D-006). Ruling on what it changes: D-007.

## Questionnaire fields (in his order)
1. Name, email, phone number, project address.
2. Project type and a short description.
3. Approximate dimensions or square footage, with an "unsure" option.
4. Desired timeline.
5. Optional budget range, with "Not sure yet" and "Prefer to discuss" as choices.

Budget wording he wants: soft. His suggestion: "Do you have an approximate investment range in mind?" plus a short line that it helps us suggest suitable options.

## Gating
- **Automatic budget cutoffs: disabled for now.** He has not settled firm minimums by project type.
- Choosing "unsure" or skipping the budget question must still let the visitor book.
- Consequence: the D-006 "qualify or get a polite note" branch is parked. Every submission goes on to the calendar. Keep the gate as a switch to turn on if he sets minimums later.

## Appointments
- Length: **1 hour** per estimate visit.
- All times Central.

| Day | Bookable windows |
|---|---|
| Monday | 8:00–11:30 AM and 3:00–6:00 PM |
| Tuesday | 8:00–9:00 AM and 2:30–6:00 PM |
| Wednesday | 8:00–11:30 AM |
| Thursday | 8:00–9:00 AM and 2:30–6:00 PM |
| Friday | 8:00–10:00 AM and 1:00–6:00 PM |
| Saturday | 8:00 AM–6:00 PM ("can be available") |
| Sunday | not bookable |

- Minimum notice: **24 hours**.
- Travel buffer: **45 minutes** between appointments.
- Events marked busy on his connected Google Calendar must block booking.

## Scheduler requirements this implies (for Eli, card #3)
Per-day windows that differ by weekday · 1-hour slots · 24-hour minimum notice · 45-minute buffer before/after · Google Calendar two-way (busy blocks, and booked visits land on his calendar) · embeddable in a Webflow page · in Tyler's own account, free tier. Cal.com and Calendly free tiers are the candidates named in D-006; which one does all of this on the free plan is [CONFIRM] on the tool's own pricing page when Eli picks.

## Ballpark calculator
Tyler understands it is a separate project (D-006) and will revisit once he has organized and checked his historical pricing. Nothing to do now.

## Asked of us
Nothing. He is waiting on the first draft (Wed 2026-10-28, D-005).
