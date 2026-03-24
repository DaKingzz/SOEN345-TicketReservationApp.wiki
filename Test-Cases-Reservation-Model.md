

| Test ID | Class | Method Tested | Scenario | Expected Result |
|:---|:---|:---|:---|:---|
| **UT-01** | `Reservation` | `Reservation(...)` | Full constructor called with all fields populated | Getters return all supplied values (ID, User, Quantity, Dates) |
| **UT-02** | `Reservation` | `setters` | Updating individual fields on an existing object | Getters reflect the updated values accurately |
| **UT-03** | `Reservation` | `Reservation()` | Default constructor called with no arguments | Returns an empty object (null values and 0 quantity) |