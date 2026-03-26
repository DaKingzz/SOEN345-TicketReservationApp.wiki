| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | EventManager | `getInstance()` | Called multiple times | Returns the same singleton instance every time | Unit Test |
| UT-02 | EventManager | `createEvent()` | User is admin but Firestore write fails | Error is logged; no callback invoked | Component Test |
| UT-03 | EventManager | `updateEvent()` | User is logged in but is not an admin | `onFailure` callback receives an exception with message containing "Admin status required" | Component Test |
| UT-04 | EventManager | `updateEvent()` | User is admin but event has no ID | `onFailure` callback receives an `IllegalArgumentException` | Component Test |
| UT-05 | EventManager | `updateEvent()` | User is admin, event has ID, Firestore write fails | `onFailure` callback receives the Firestore exception | Component Test |
| UT-06 | EventManager | `deleteEvent()` | User is logged in but is not an admin | `onFailure` callback receives an exception with message containing "Admin status required" | Component Test |
| UT-07 | EventManager | `deleteEvent()` | User is admin but Firestore delete fails | `onFailure` callback receives the Firestore exception | Component Test |
| UT-08 | EventManager | `listenToEvents()` | Snapshot listener fires with a valid `QuerySnapshot` | Callback receives a list containing the deserialized `Event` objects | Component Test |
| UT-09 | EventManager | `listenToEvents()` | Snapshot listener fires with a `FirebaseFirestoreException` | Callback is never invoked | Component Test |