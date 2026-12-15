# QA Checklist: MVP Flows

Run on `main` before every demo. Record the date, tester and result. Any blocking defect becomes a P1 bug issue.

| Run date | Tester | Commit | Result |
| --- | --- | --- | --- |
| | | | |

## Flow 1: Browse rooms (MVP-1)

- [ ] Room list opens and shows 10 rooms
- [ ] Each room shows name, floor, capacity and equipment

## Flow 2: View availability (MVP-2)

- [ ] Choosing a room and a date shows 12 slots from 08:00 to 20:00
- [ ] Booked and blocked slots are marked and cannot be selected

## Flow 3: Book a room (MVP-3)

- [ ] A free slot can be booked with name, `@astanait.edu.kz` email and purpose
- [ ] A non-AITU email (for example `test@gmail.com`) shows an error and nothing is saved
- [ ] After booking, the slot shows Booked without a page reload

## Flow 4: No double booking (MVP-4)

- [ ] Booking an already booked slot shows "This slot is already taken"
- [ ] Automated test `booking.conflict.test.js` is green in the latest CI run

## Flow 5: My bookings and cancel (MVP-5)

- [ ] Entering my email lists only my future bookings
- [ ] Cancelling a booking frees the slot in the availability grid

## Flow 6: Filters (MVP-6, Should Have)

- [ ] Capacity filter shows only rooms with enough seats
- [ ] Equipment filter shows only rooms with the selected equipment
- [ ] "Free at" filter hides rooms booked at that hour

## General

- [ ] Pages work on a phone screen (Chrome DevTools, 375 px width)
- [ ] No errors in the browser console during the flows above
