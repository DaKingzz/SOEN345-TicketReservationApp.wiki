

| Test ID | Class | Method Tested | Scenario | Expected Result |
|:---|:---|:---|:---|:---|
| **UT-01** | `ReservationManager` | `createReservation()` | User attempts to book while not logged in | Throws `IllegalStateException` |
| **UT-02** | `ReservationManager` | `createReservation()` | Sufficient seats available; transaction succeeds | Database updates seat count; reservation is saved; email confirmation is triggered |
| **UT-03** | `ReservationManager` | `createReservation()` | Requested seats exceed availability | Transaction fails with "Not enough seats" error; no database write occurs |
| **UT-04** | `ReservationManager` | `createReservation()` | Database transaction fails | Error alert is shown to user; no confirmation email is sent |