<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventManager — Test Cases</h1>

Test ID | Class | Method Tested | Scenario | Expected Result
-- | -- | -- | -- | --
UT-01 | EventManager | getInstance() | Singleton — calling getInstance() twice returns the same reference | Both instances are identical
UT-02 | EventManager | createEvent() | User is not logged in | Exception thrown: user not logged in
UT-03 | EventManager | createEvent() | User is logged in and is an admin | Event is saved to Firestore
UT-04 | EventManager | createEvent() | User is logged in but not an admin | Event is NOT saved; permission error thrown
UT-05 | EventManager | updateEvent() | User is not logged in | Exception thrown: user not logged in
UT-06 | EventManager | updateEvent() | User is logged in but not an admin | Update is NOT applied; permission error thrown
UT-07 | EventManager | updateEvent() | User is logged in and is an admin | Event is updated in Firestore
UT-08 | EventManager | deleteEvent() | User is not logged in | Exception thrown: user not logged in
UT-09 | EventManager | deleteEvent() | User is logged in but not an admin | Delete is NOT applied; permission error thrown
UT-10 | EventManager | deleteEvent() | User is logged in and is an admin | Event is removed from Firestore
UT-11 | EventManager | getEvents() | Firestore returns a list of event documents | Returns array of matching event objects

</body></html><!--EndFragment-->
</body>
</html>