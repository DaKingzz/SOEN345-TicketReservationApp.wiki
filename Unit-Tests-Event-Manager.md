<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventManager — Test Cases</h1>

| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | EventManager | `getInstance()` | Called multiple times | Returns the same singleton instance every time | Unit Test |
| UT-02 | EventManager | `createEvent()` | User is not logged in | Throws `IllegalStateException` | Component Test |
| UT-03 | EventManager | `createEvent()` | User is logged in as admin and Firestore write succeeds | Event ID is assigned and `DocumentReference.set()` is called | Component Test |
| UT-04 | EventManager | `createEvent()` | User is logged in as admin but Firestore write fails | Error is logged; no callback invoked | Component Test |
| UT-05 | EventManager | `createEvent()` | User is logged in but is not an admin | Firestore collection is never accessed | Component Test |
| UT-06 | EventManager | `updateEvent()` | User is not logged in | `onFailure` callback receives an `IllegalStateException` | Component Test |
| UT-07 | EventManager | `updateEvent()` | User is logged in but is not an admin | `onFailure` callback receives an exception with message containing "Admin status required" | Component Test |
| UT-08 | EventManager | `updateEvent()` | User is admin but event has no ID | `onFailure` callback receives an `IllegalArgumentException` | Component Test |
| UT-09 | EventManager | `updateEvent()` | User is admin, event has ID, Firestore write succeeds | `onSuccess` callback is invoked | Component Test |
| UT-10 | EventManager | `updateEvent()` | User is admin, event has ID, Firestore write fails | `onFailure` callback receives the Firestore exception | Component Test |
| UT-11 | EventManager | `deleteEvent()` | User is not logged in | `onFailure` callback receives an `IllegalStateException` | Component Test |
| UT-12 | EventManager | `deleteEvent()` | User is logged in but is not an admin | `onFailure` callback receives an exception with message containing "Admin status required" | Component Test |
| UT-13 | EventManager | `deleteEvent()` | User is admin and Firestore delete succeeds | `onSuccess` callback is invoked | Component Test |
| UT-14 | EventManager | `deleteEvent()` | User is admin but Firestore delete fails | `onFailure` callback receives the Firestore exception | Component Test |
| UT-15 | EventManager | `getEvents()` | Firestore query succeeds and returns documents | Callback receives a list containing the deserialized `Event` objects | Component Test |
| UT-16 | EventManager | `getEvents()` | Firestore query fails | Callback receives an empty list | Component Test |
| UT-17 | EventManager | `listenToEvents()` | Snapshot listener fires with a valid `QuerySnapshot` | Callback receives a list containing the deserialized `Event` objects | Component Test |
| UT-18 | EventManager | `listenToEvents()` | Snapshot listener fires with a `FirebaseFirestoreException` | Callback is never invoked | Component Test |

</body></html><!--EndFragment-->
</body>
</html>