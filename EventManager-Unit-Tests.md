# EventManager Unit Tests

## Overview

This page documents the unit tests for the `EventManager` class, located in `com.soen345.ticketreservation.event`. These tests verify that event creation, updating, deletion, and retrieval behave correctly under various conditions, including authentication state, admin privileges, and Firestore responses.

Tests are written using **JUnit 5** and **Mockito**, with Firebase Firestore and `AuthManager` dependencies fully mocked to ensure tests run in isolation without requiring a live Firebase connection.

---

## Test Setup

| Component | Description |
|---|---|
| `FirebaseFirestore` | Mocked via `MockedStatic` to intercept static `getInstance()` calls |
| `AuthManager` | Mocked via `MockedStatic` to intercept static `getInstance()` calls |
| `EventManager` | Instantiated directly with injected mock dependencies via constructor |

`@BeforeEach` initializes a fresh `EventManager` instance and opens the static mocks. `@AfterEach` closes them to avoid state leaking between tests.

---

## Test Cases

### Singleton Behaviour

#### `getInstance_returnsSameInstance`
Verifies that `EventManager.getInstance()` returns the same instance on repeated calls, confirming the singleton pattern is correctly implemented.

---

### `createEvent`

#### `createEvent_notLoggedIn_throwsIllegalStateException`
When the user is not logged in, calling `createEvent()` should immediately throw an `IllegalStateException` without attempting to write to Firestore.

#### `createEvent_admin_savesEventSuccessfully`
When the user is logged in and has admin privileges, the event is saved to Firestore. The test verifies that:
- A new document reference is generated
- The event's ID is set to the generated document ID (`"test-event-id"`)
- `DocumentReference.set()` is called with the event object

#### `createEvent_admin_saveFails_logsError`
When the Firestore write fails (the failure listener fires), the test confirms the error is handled gracefully — the method does not throw an uncaught exception, and the event ID is still set from the pre-allocated document reference.

#### `createEvent_notAdmin_doesNotSave`
When the user is logged in but does **not** have admin privileges, `createEvent()` should not interact with Firestore at all. Verified by confirming `db.collection()` is never called.

---

### `updateEvent`

#### `updateEvent_notLoggedIn_callsOnFailure`
When the user is not logged in, the failure callback receives an `IllegalStateException` and the success callback is never invoked.

#### `updateEvent_notAdmin_callsOnFailure`
When the user is logged in but lacks admin privileges, the failure callback receives an exception with a message containing `"Admin status required"`.

#### `updateEvent_missingId_callsOnFailure`
When the event object has no ID set, the failure callback receives an `IllegalArgumentException`. This guards against accidentally overwriting unintended documents.

#### `updateEvent_success_callsOnSuccess`
When the user is an admin, the event has a valid ID, and Firestore confirms the write, the success callback is invoked.

#### `updateEvent_failure_callsOnFailure`
When Firestore returns a failure, the failure callback receives the exact exception thrown by Firestore.

---

### `deleteEvent`

#### `deleteEvent_notLoggedIn_callsOnFailure`
When the user is not logged in, the failure callback receives an `IllegalStateException`.

#### `deleteEvent_notAdmin_callsOnFailure`
When the user lacks admin privileges, the failure callback receives an exception with a message containing `"Admin status required"`.

#### `deleteEvent_success_callsOnSuccess`
When the user is an admin and Firestore confirms the deletion, the success callback is invoked.

#### `deleteEvent_failure_callsOnFailure`
When Firestore returns a failure during deletion, the failure callback receives the exact exception.

---

### `getEvents`

#### `getEvents_success_returnsList`
A one-time Firestore fetch returns a `QuerySnapshot` containing one document. The test verifies the callback receives a list with exactly one `Event` object mapped from that document.

#### `getEvents_failure_returnsEmptyList`
When the Firestore fetch fails, the callback still receives a non-null, empty list rather than `null` or an exception.

---

### `listenToEvents`

#### `listenToEvents_triggersCallback`
Attaches a real-time snapshot listener to the `events` collection. When a `QuerySnapshot` is delivered (simulated via `ArgumentCaptor`), the callback receives a correctly populated list of events.

#### `listenToEvents_error_doesNotTriggerCallback`
When the snapshot listener fires with a `FirebaseFirestoreException` (and a `null` snapshot), the callback is **not** invoked, leaving the result reference as `null`. This prevents the UI from being updated with stale or invalid data.

---

## Coverage Summary

| Feature | Scenarios Covered |
|---|---|
| Singleton | Returns same instance |
| `createEvent` | Not logged in, admin success, admin Firestore failure, not admin |
| `updateEvent` | Not logged in, not admin, missing ID, Firestore success, Firestore failure |
| `deleteEvent` | Not logged in, not admin, Firestore success, Firestore failure |
| `getEvents` | Firestore success, Firestore failure |
| `listenToEvents` | Snapshot received, Firestore error |