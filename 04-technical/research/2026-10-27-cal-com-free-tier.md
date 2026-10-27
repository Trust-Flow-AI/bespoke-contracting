<!-- Lifecycle: RECORD · research for content kit [CONFIRM] 6 and D-007 · read 2026-10-27 · Trustflow-OPs #111 -->
# Cal.com free tier vs. Tyler's booking spec, fact-checked 2026-10-27

**Question (D-007, content kit [CONFIRM] 6):** does Cal.com's free Individuals plan, in Tyler's own account, do custom booking questions, a 45-minute buffer between bookings, 24 hours' minimum notice, per-weekday windows (Saturdays yes, Sundays no) and Google Calendar busy-time blocking? If anything is paid-only, which free alternative covers all of it?

**Answer: yes, all five are on Cal.com's free plan.** No fallback is needed. Every setting is documented on a Cal.com help page that names no plan restriction, the pricing page's feature breakdown shows the Individual (Free) column checked for each one, and the 45-minute value is a literal entry in the buffer dropdown in Cal.com's source. Google Calendar appointment schedules on a free or Business Starter account would also cover the spec (one booking page, one calendar checked); Calendly Free would too but with one event type and one calendar connection. Details and sources below; everything was read on 2026-10-27.

## Cal.com Individuals (Free) against the spec

| Spec item (D-007) | Cal.com setting | On the free plan? | Source |
|---|---|---|---|
| Questionnaire fields (name, email, phone, address, project type, description, size with "unsure", timeline, optional budget) | Booking Questions on the booking link: choose an input type, label, placeholder, tick "required" or leave optional; each question gets an identifier for prefill and webhooks | Yes. Help page names no plan limit; pricing breakdown row "Change booking questions" is checked in the Individual column | [S1], [S2] |
| 45-minute travel buffer | Limits & buffers tab, "Before event" and "After event" select boxes "in minutes" | Yes. Dropdown values in source: 0 (default), 5, 10, 15, 20, 30, 45, 60, 90, 120 minutes, for both before and after; pricing row "Buffer before & after events" checked for Individual | [S3], [S4], [S5], [S2] |
| 24 hours' minimum notice | Limits & buffers tab, "Minimum notice": "enter a value and choose minutes, hours, or days"; Cal.com uses the higher of the link's value and the schedule's minimum | Yes. Source confirms the unit selector is minutes / hours / days; pricing row "Minimum notice" checked for Individual | [S6], [S5], [S2] |
| Per-weekday windows, two ranges on some days, Saturday on, Sunday off | Availability schedule: "In Weekly hours, choose when you're available each day"; toggle beside a day turns it off ("Unavailable"); "Add new time slot" adds a second range on a day; Timezone menu per schedule (America/Chicago) | Yes. Neither help page names a plan limit; pricing row "Control your meeting availability" ("Set specific days, hours, and availability rules") checked for Individual | [S7], [S8], [S2] |
| Google Calendar busy events block slots; booked visits land on his calendar | Connect Google Calendar (app store listing priced "Free"); Cal.com "checks for conflicts across all of a user's connected calendars when determining availability" by default; "If a connected calendar has a busy event at that time, you'll see a conflict reason" | Yes. Free card says "Unlimited event types & calendars"; pricing row "Unlimited calendar connections" checked for Individual | [S9], [S10], [S11], [S2] |
| Embed on the Webflow page | Inline embed: "Show the embed inline anywhere on the webpage", snippet from the in-app Embed Snippet Generator | Yes. Page names no plan limit | [S12] |

Free plan card, verbatim (pricing page, 2026-10-27): "Free forever", "1 user", "Unlimited event types & calendars", "Email & SMS notifications", "Integrate with 100+ apps", "Mobile App", "Browser Extension", "Accept Stripe & PayPal payments", "Two-way Salesforce & HubSpot sync", "1-click import Calendly events". Teams ($12 per user/month billed yearly) adds round-robin, managed and collective event types, recurring events, customizable notifications, "Remove Cal.com branding, Routing forms, Booking analytics, Custom APIs". [S2]

How the pricing breakdown was read: the page is a Framer build with no text labels in the cells. Each feature row has four cells (Individual, Teams, Organizations, Enterprise); an included feature carries a "Check, checkmark" SVG in the cell, an excluded one leaves the cell empty. Check of the method: the Teams-only row "Insights - analytics" has an empty Individual cell and checks in the other three; "Minimum notice", "Buffer before & after events", "Change booking questions", "Control your meeting availability", "Unlimited calendar connections" and "Time-slot intervals" have a check in all four. Parsed from the saved HTML of https://cal.com/pricing on 2026-10-27.

## Setup notes for Eli (from the sources, not from an account test)

- **Buffer: set 45 on one side only, then test-book.** Cal.com treats a buffer as busy and says "Every meeting creates a protected time window around it. Other meetings cannot be scheduled inside this protected window" [S3]. Tyler asked for 45 minutes *between* visits. If both "Before event" and "After event" are 45, the second visit's before-window cannot sit inside the first visit's after-window, which reads as a 90-minute gap between two visits. Our reading, not a documented claim: set "After event" = 45 minutes (travel after each visit) and leave "Before event" at the default, then book two test slots and confirm the gap is 45 minutes. `[CONFIRM in the account]`
- **Minimum notice:** value 24, unit "hours" (or 1 day) on the booking link's Limits & buffers tab [S6]. The schedule can carry its own minimum; the higher wins.
- **Windows:** one schedule, timezone America/Chicago; Mon, Wed need one range each, Tue, Thu, Fri two ranges ("Add new time slot"), Sat 8:00 AM to 6:00 PM, Sun toggled off [S7], [S8]. Date overrides exist for holidays [S13].
- **Slot length:** 60-minute event; "Time-slot intervals" is also on the free plan if Tyler wants starts on the hour only [S2].
- **Google Calendar:** connect under Apps, pick the calendar to check for conflicts and the calendar bookings are written to; the Troubleshoot page shows which calendars are being checked [S10], [S11].
- **Conflict scope:** per-link calendar selection is only for individual links, which is what this is [S10].

## Fallbacks, read the same day

**Google Calendar appointment schedules (free personal account or Workspace Business Starter).** "With a personal Google Account or Workspace Business Starter plan, you can create a single booking page" [S14]. The free page carries: weekly availability with "Add another period to this day" and "Unavailable all day" per weekday, "Adjusted availability" for specific dates, a scheduling window with a minimum lead time (default "4-hour minimum lead time", changeable), "Buffer time: Add time between appointments on your calendar", "Maximum bookings per day", a booking form with first name, last name and email required plus "Add an item" for more fields, and "Check calendars for availability" [S15]. None of those settings is marked premium on the help page. The premium chart lists only seven paid features: more than one schedule, automatic email reminders, "Check availability across multiple calendars", payments, "Verify emails to prevent spam bookings", secondary calendars, co-hosts [S14]. So a free Google account covers the spec against Tyler's one calendar, with no spam-verification and no reminder emails. Not established from the page: the exact buffer values and lead-time units offered (the page gives no lists) and whether the booking form's extra fields allow dropdown choices (the page says "Add an item" and nothing about field types). Cannot be created from the phone app [S15].

**Calendly Free.** "One event type", "One calendar connection", "One-on-one scheduling", "Customizable booking page" [S16]. Invitee questions: "Plans: All plans", up to 10 custom questions per event type, optional or required, types One line, Multiple lines, Radio buttons, Checkboxes, Dropdown, Phone number [S17]. Buffers: "Plans: All plans", set under More options > Limits and buffers, any number of minutes, examples 15 and 30 [S18]. Minimum scheduling notice: on the "Availability best practices" page, header "Plans: All plans", set in the event type's Availability section [S19]. Per-weekday windows were not read against a Calendly page (not needed once Cal.com covers the spec). One event type is enough for Tyler's single "estimate visit"; the one-calendar cap matches his one Google Calendar. Paid plans start at Standard $10 per seat per month [S16].

## What stays open

1. The 45-minute gap behaviour with buffers on both sides is our reading of the doc, confirm by test-booking in Tyler's account (above).
2. Google's buffer-value list, lead-time units and booking-form field types are not on the help page; only relevant if the fallback is ever used.
3. Nothing here was tested in a live account; all claims are from the vendors' pages and Cal.com's source on 2026-10-27.

## Sources (all read 2026-10-27)

- [S1] Cal.com help, "Booking Questions": https://cal.com/docs/core-features/event-types/booking-questions
- [S2] Cal.com pricing page, plan cards and "Feature breakdown" table: https://cal.com/pricing (HTML saved and parsed the same day; method described above)
- [S3] Cal.com help, "Event buffers": https://cal.com/help/event-types/event-buffer.md (also https://cal.com/docs/core-features/event-types/event-buffer)
- [S4] Cal.com help, "How to set buffer time": https://cal.com/docs/how-to-guides/how-to-set-buffer-time
- [S5] Cal.com source, `main` at commit 56da01b4b1664894b784aca636eccab0c56cc141 (2026-10-27T07:46:24Z): `packages/features/eventtypes/lib/getDefinedBufferTimes.ts` returns `[5, 10, 15, 20, 30, 45, 60, 90, 120]` (before-event list); `packages/features/eventtypes/components/tabs/limits/EventLimitsTab.tsx` builds the after-event list from the same literal array with a 0 "default" entry, and `MinimumBookingNoticeInput` offers `durationTypeOptions` minutes / hours / days. https://github.com/calcom/cal.com/blob/main/packages/features/eventtypes/lib/getDefinedBufferTimes.ts and https://github.com/calcom/cal.com/blob/main/packages/features/eventtypes/components/tabs/limits/EventLimitsTab.tsx
- [S6] Cal.com help, "Minimum notice": https://cal.com/docs/core-features/event-types/minimum-notice (same text at https://cal.com/help/event-types/min-notice.md)
- [S7] Cal.com help, "Set up your availability": https://cal.com/help/availabilities/availability-dashboard-overview.md
- [S8] Cal.com help, "Multiple time slots per day": https://cal.com/help/availabilities/multiple-slots.md
- [S9] Cal.com app store, "Google Calendar", price shown "Free": https://cal.com/apps/google-calendar
- [S10] Cal.com help, "Link Specific Checking for Conflicts": https://cal.com/help/event-types/eventtype-specific-checking-for-conflicts.md
- [S11] Cal.com help, "Troubleshoot your availability": https://cal.com/help/availabilities/troubleshoot-your-availability.md
- [S12] Cal.com help, "Adding embed to your webpage": https://cal.com/help/embedding/adding-embed.md
- [S13] Cal.com help, "Date overrides": https://cal.com/help/availabilities/date-overrides.md
- [S14] Google Calendar Help, "Compare premium features for appointment schedules": https://support.google.com/calendar/answer/16287038 (table parsed from the saved HTML: columns Google One Premium / AI Pro / AI Ultra, Workspace Individual, Business Standard & Plus, Enterprise Standard & Plus, Education, Nonprofits; no free column, the free entitlement is the prose sentence quoted above)
- [S15] Google Calendar Help, "Create an appointment schedule": https://support.google.com/calendar/answer/10729749
- [S16] Calendly pricing: https://calendly.com/pricing
- [S17] Calendly Help, "How to add or remove invitee questions": https://calendly.com/help/how-to-add-or-remove-invitee-questions
- [S18] Calendly Help, "How to use buffers" (updated Aug 20, 2026): https://calendly.com/help/how-to-use-buffers
- [S19] Calendly Help, "Availability best practices": https://calendly.com/help/how-to-fine-tune-your-availability-settings

Help-centre index used to find the Cal.com pages: https://cal.com/help/llms.txt. Pages that returned 404 on 2026-10-27 and were not used: cal.com/docs/core-features/event-types/event-limits, cal.com/docs/core-features/availability, cal.com/docs/core-features/app-store/google-calendar.
