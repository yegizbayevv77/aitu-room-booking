# Agreed MVP: AITU Room Booking

The MVP for Sprint 1 is 6 Must-Have items: a student can browse rooms, see free slots, book one, cancel it, and never collide with another booking. Should and Could items enter the sprint only after every Must item is Done.

| ID | Feature / MVP Element | Priority | Definition of Done | Issues |
| --- | --- | --- | --- | --- |
| MVP-1 | Room catalog (name, floor, capacity, equipment) | Must Have | Room list loads from seed data (10 sample rooms) and shows all fields | #7, #8 |
| MVP-2 | Daily availability grid (1-hour slots, 08:00–20:00) | Must Have | For a chosen room and date, each slot shows Free or Booked; booked slots cannot be selected | #9, #10 |
| MVP-3 | Create booking (name, AITU email, purpose) | Must Have | Only `@astanait.edu.kz` emails accepted; booking is saved and the slot shows Booked at once | #11, #12 |
| MVP-4 | Double-booking prevention on the server | Must Have | Overlapping request returns HTTP 409; parallel-request test passes in CI | #11, #13 |
| MVP-5 | My bookings and cancellation | Must Have | Student sees own future bookings by email; cancel frees the slot immediately | #14 |
| MVP-6 | Room filters (capacity, equipment, free at a time) | Should Have | Displayed rooms update correctly for each filter; unit tests cover filter logic | #15 |
| MVP-7 | Admin page: add/edit rooms, block slots for classes | Should Have | Admin-only page; blocked slots show as Unavailable to students | #16 |
| MVP-8 | Booking rules (max 2 hours per booking, max 7 days ahead) | Could Have | Rule-breaking requests are rejected with a clear message | — |
| MVP-9 | Repository docs and QA evidence | Must Have | README, CHARTER, MVP, PRIOR_WORK, RACI and QA checklist are current, structured and linked to board issues | #1, #17, #18 |
| MVP-10 | AITU Microsoft SSO login | Won't Have (v1) | Deferred to v2 | — |
| MVP-11 | Email / Telegram reminders | Won't Have (v1) | Deferred to v2 | — |
| MVP-12 | Timetable integration, QR check-in, analytics, mobile apps | Won't Have (v1) | Deferred to v2 or later | — |

## Rationale for Deferred Features

- **SSO login (MVP-10):** needs approval and access from the AITU IT department, which is outside the project's control in 2 weeks. In v1 the student is identified by an AITU email address; this limitation is documented.
- **Reminders (MVP-11):** require a mail service or a Telegram bot and do not change the core booking flow.
- **Timetable integration and QR check-in (MVP-12):** depend on official university data and hardware at the doors. In v1 the admin blocks class hours by hand.
- **Mobile apps (MVP-12):** a responsive web page already works on phones, so native apps add cost without new value for the MVP.

Adding any of these to v1 would multiply integration points, break the 2-week timeline and leave less time for reviews and tests, which Track B scores directly.

## Scope Change Rule

A new feature request is written as an issue with the label `scope-change`. The developer decides, together with the instructor, whether it replaces an existing item; the trade-off is recorded in the issue before any work starts.
