<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventManager — Test Cases</h1>
<p>Unit tests covering Singleton, Create, Update, Delete, and Read operations.</p>

Test ID | Scenario | Steps | Expected Result
-- | -- | -- | --
TC-01 | Singleton pattern | 1. Call EventManager.getInstance() twice <br> 2. Compare both references | Both instances are identical (same reference)
TC-02 | Create event — not logged in | 1. Mock currentUser as null <br> 2. Call createEvent() with event data | Exception thrown: user not logged in
TC-03 | Create event — logged in as admin (happy path) | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning true <br> 3. Mock Firestore add() to succeed <br> 4. Call createEvent() with event data | Event is saved to Firestore; no exception thrown
TC-04 | Create event — logged in but not admin | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning false <br> 3. Call createEvent() with event data | Event is NOT saved to Firestore; permission error thrown
TC-05 | Update event — not logged in | 1. Mock currentUser as null <br> 2. Call updateEvent() with event data | Exception thrown: user not logged in
TC-06 | Update event — logged in but not admin | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning false <br> 3. Call updateEvent() with event data | Update is NOT applied to Firestore; permission error thrown
TC-07 | Update event — logged in as admin (happy path) | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning true <br> 3. Mock Firestore update() to succeed <br> 4. Call updateEvent() with event data | Event is updated in Firestore; no exception thrown
TC-08 | Delete event — not logged in | 1. Mock currentUser as null <br> 2. Call deleteEvent() with event ID | Exception thrown: user not logged in
TC-09 | Delete event — logged in but not admin | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning false <br> 3. Call deleteEvent() with event ID | Delete is NOT applied to Firestore; permission error thrown
TC-10 | Delete event — logged in as admin (happy path) | 1. Mock currentUser as valid user <br> 2. Mock isAdmin() returning true <br> 3. Mock Firestore delete() to succeed <br> 4. Call deleteEvent() with event ID | Event is removed from Firestore; no exception thrown
TC-11 | Get all events (happy path) | 1. Mock Firestore getDocs() to return list of event documents <br> 2. Call getEvents() | Returns array of event objects matching mocked Firestore data

</body></html><!--EndFragment-->
</body>
</html>