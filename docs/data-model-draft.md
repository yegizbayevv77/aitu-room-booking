# Data Model Draft (v0.1)

Bookings are stored per 1-hour slot. A 2-hour booking is two rows. This lets the database itself reject double booking with a unique constraint.

## Room

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER, PK | |
| name | TEXT | Sample name, e.g. "Room 1.101" |
| floor | INTEGER | |
| capacity | INTEGER | Seats |
| equipment | TEXT | Comma-separated: projector, whiteboard, pcs |
| is_active | INTEGER (0/1) | Admin can hide a room |

## Booking

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER, PK | |
| room_id | INTEGER, FK → Room.id | |
| date | TEXT (YYYY-MM-DD) | |
| start_hour | INTEGER (8–19) | Slot is start_hour:00 to start_hour+1:00 |
| student_name | TEXT | |
| email | TEXT | Must end with `@astanait.edu.kz` |
| purpose | TEXT | |
| created_at | TEXT (ISO time) | |

Constraint: `UNIQUE (room_id, date, start_hour)`. A second insert for the same slot fails, and the API returns HTTP 409.

Cancellation deletes the row, which frees the slot.

## BlockedSlot

| Field | Type | Notes |
| --- | --- | --- |
| id | INTEGER, PK | |
| room_id | INTEGER, FK → Room.id | |
| date | TEXT (YYYY-MM-DD) | |
| start_hour | INTEGER (8–19) | |
| reason | TEXT | e.g. "Class" |

Constraint: `UNIQUE (room_id, date, start_hour)`. The booking API checks BlockedSlot inside the same transaction before inserting a Booking.

## Planned API (v1)

| Method | Path | Purpose | Issue |
| --- | --- | --- | --- |
| GET | `/api/rooms` | List rooms (with filters later) | #7, #15 |
| GET | `/api/rooms/:id/availability?date=` | 12 slots with free / booked / blocked | #9 |
| POST | `/api/bookings` | Create booking; 201 or 409 | #11 |
| GET | `/api/bookings?email=` | My future bookings | #14 |
| DELETE | `/api/bookings/:id` | Cancel booking | #14 |
| POST | `/api/admin/rooms`, `/api/admin/blocked-slots` | Admin actions | #16 |
