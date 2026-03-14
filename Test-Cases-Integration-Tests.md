| Test ID | Classes Under Test | Method Tested | Scenario | Expected Result | Test Type |
|---------|--------------------|---------------|----------|-----------------|-----------|
| IT-01 | EventManager + AuthManager | `createEvent()` | `AuthManager` reports user is not logged in | Throws `IllegalStateException` | Integration Test |
| IT-02 | EventManager + AuthManager | `createEvent()` | `AuthManager` reports logged-in user with role `"admin"` | Event is saved to Firestore and its `eventId` is set to the generated document ID | Integration Test |
| IT-03 | EventManager + AuthManager | `createEvent()` | `AuthManager` reports logged-in user with role `"customer"` | Firestore events collection is never accessed | Integration Test |
| IT-04 | EventManager + AuthManager | `updateEvent()` | `AuthManager` reports user is not logged in | `onFailure` callback receives an `IllegalStateException` | Integration Test |
| IT-05 | EventManager + AuthManager | `updateEvent()` | `AuthManager` reports logged-in user with role `"admin"` | Firestore `set()` is called and `onSuccess` callback fires | Integration Test |
| IT-06 | EventManager + AuthManager | `deleteEvent()` | `AuthManager` reports user is not logged in | `onFailure` callback receives an `IllegalStateException` | Integration Test |
| IT-07 | EventManager + AuthManager | `deleteEvent()` | `AuthManager` reports logged-in user with role `"admin"` | Firestore `delete()` is called and `onSuccess` callback fires | Integration Test |
| IT-08 | EventManager + AuthManager | `getEvents()` | Firestore returns a single document | `callback` receives a deserialized list with 1 event | Integration Test |
| IT-09 | EventManager + AuthManager | `getEvents()` | Firestore query fails | `callback` receives an empty list | Integration Test |