# Manual test summary

The assignment accepts manual testing. Record the steps and result; screenshots
from the database are optional unless requested by the instructor.

Use `dotnet run -- test` for repeatable manual tests. It resets
`holiday_maker_test` at startup, so do not use it to test persistence across
restarts. Check persistence with a separate database that is not reset on
startup; do not use production data.

## Results

1. **Available and occupied rooms — Pass.** Searching Miami for 1 guest,
   December 10–13 showed room 2 and omitted occupied room 1. In a later Nice
   search for December 10–20, rooms 17 and 20 were shown.

2. **Check-in on the previous checkout day — Pass.** Searching Malmo for
   1 guest, December 28–29, showed room 8, whose previous booking checks out
   on December 28. Rooms 6 and 7 were also available.

3. **Overlapping bookings, including one period containing another — Pass.**
   A Miami search for December 11–12 omitted room 1, booked December 10–13.
   A search for December 9–17 also omitted room 1, whose existing bookings
   fall inside that period, and room 4, whose December 15–20 booking overlaps
   it. DataGrip confirmed room 4's booking.

4. **Too many guests — Pass.** Searching Nice for 5 guests from December
   28–30 returned no rooms. The largest room holds 4 guests.

5. **Combined filters and sorting — Pass.** The Miami search for 1 guest,
   December 17–18, with pool and restaurant required, maximum beach distance
   200 m and town-centre distance 1,200 m returned Seaside Hotel rooms 1, 2
   and 3. Sorting by lowest price showed them in ascending order. The highest-
   rating option was also observed sorting ratings in descending order.

6. **Changing guest count within room capacity — Pass.** Booking 12 was
   changed from 4 guests to 2. A value above the room's capacity was rejected.
   Entering 0 prompted for a positive whole number; entering the current guest
   count again was accepted and reported as updated.

7. **Cancellation frees the room — Pass.** Booking 3 was cancelled, and the
   same room was successfully booked again for the same dates.

8. **Data persists after restart — Not tested.** Create a booking in a
   persistent, non-reset test database, exit the app, restart it against the
   same database, and confirm the booking is still listed.

## Other observed checks

- Adam was registered as customer 6 and selected.
- A Nice search for 1 guest, December 10–20, with a restaurant required
  returned rooms 17 and 20. Booking room 17 was confirmed as booking 26:
  10 nights at 650 per night, total 6,500.
- Requiring a 100 m maximum distance to Nice's town centre returned no rooms,
  as the seeded Nice accommodation is 900 m from the centre.
- An October check-in date and same-day checkout were rejected.
