## EventManager

The `EventManager` class serves as the data access layer for event-related operations in the ticket reservation app. It acts as a bridge between the application logic and Firebase Firestore, handling creating, updating, deleting, and fetching events (CRUD). It also enforces business rules — checking whether the current user is logged in and whether they have admin privileges before allowing any write operations.

---

## Test Class Overview

The mocks in this test class exist to completely isolate `EventManager` from any real external dependencies. Since the class relies on Firebase Firestore for database operations and `AuthManager` for authentication state, using real instances would require a live network connection, a configured Firebase project, and an actual authenticated user — making tests slow, fragile, and environment-dependent.

By mocking these dependencies and their associated return types (collections, documents, tasks, and query results), every test can run instantly, offline, and with full control over both success and failure scenarios.

---

## Mocks

<img width="435" height="681" alt="image" src="https://github.com/user-attachments/assets/b5b62adf-d857-4619-8923-addfaf1ba339" />

---

## Setup & Teardown

**Before each test**, dependencies are initialized so that they can be used across every test.

<img width="486" height="148" alt="image" src="https://github.com/user-attachments/assets/76482a95-ec43-4d45-8180-d6dda5bf2aa2" />

**After every test**, mocks are closed so they don't leak and affect other tests. The goal is to maintain a stable and clean test execution.

<img width="251" height="117" alt="image" src="https://github.com/user-attachments/assets/a8b11d1a-b656-4137-9493-d8ace4c3d71e" />

---

## Singleton Test

Test to validate that `EventManager` is indeed a singleton.

<img width="651" height="233" alt="image" src="https://github.com/user-attachments/assets/a11b6e9e-45c4-4e41-845e-a08024b1e873" />

---

## CREATE

Test to make sure that it throws an error if you create an event without being logged into the app.

<img width="702" height="163" alt="image" src="https://github.com/user-attachments/assets/240a1cb3-c2b0-4140-a71d-6e2674af3dfc" />

Test to make sure that the happy path works — user logged in and is an admin.

<img width="729" height="611" alt="image" src="https://github.com/user-attachments/assets/c2bb741b-7d74-40dd-b3f0-8054555bb2c6" />

Test to make sure that if the user is not an admin, it will not save the event to Firebase.

<img width="647" height="319" alt="image" src="https://github.com/user-attachments/assets/2261583e-5bb1-4e60-8cbe-696791fbc850" />

---

## UPDATE

Test to make sure that a user who is not logged in cannot update an event.

<img width="671" height="242" alt="image" src="https://github.com/user-attachments/assets/7541d423-a4af-4bc2-813f-7ee22783fbc1" />

Test to make sure that a user who is not an admin cannot update an event.

<img width="717" height="361" alt="image" src="https://github.com/user-attachments/assets/cd48187a-e5e7-4fd9-a515-9273bc1a23da" />

Test happy path for a logged in admin to update an event.

<img width="776" height="587" alt="image" src="https://github.com/user-attachments/assets/ca08be9b-aa57-4538-9b1c-66e5b65adc9d" />

---

## DELETE

Test to make sure that you need to be logged in to delete an event.

<img width="618" height="175" alt="image" src="https://github.com/user-attachments/assets/58b04bbf-c9ea-4b81-8d68-e0a7396e2489" />

Test to make sure that you need to be an admin to delete an event.

<img width="653" height="312" alt="image" src="https://github.com/user-attachments/assets/987f49fe-0efb-4362-837a-12cc79f90291" />

Test happy path for a logged in admin to delete an event.

<img width="751" height="525" alt="image" src="https://github.com/user-attachments/assets/6269ac90-a0f1-427d-999b-4b0132a16231" />

---

## READ

Test happy path for retrieving the list of events.

<img width="832" height="511" alt="image" src="https://github.com/user-attachments/assets/64bc3495-3154-4fc6-a49b-d7aa38f74919" />