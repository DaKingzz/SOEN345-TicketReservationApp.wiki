The EventManager class serves as the data access layer for event-related operations in the ticket reservation app. It acts as a bridge between the application logic and Firebase Firestore, handling creating, updating, deleting, and fetching events(CRUD). It also enforces business rules. It checks whether the current user is logged in and whether they have admin privileges before allowing any write operations.

The mocks in this test class exist to completely isolate EventManager from any real external dependencies. Since the class relies on Firebase Firestore for database operations and AuthManager for authentication state, using real instances would require a live network connection, a configured Firebase project, and an actual authenticated user making tests slow, fragile, and environment-dependent. By mocking these dependencies and their associated return types (collections, documents, tasks, and query results), every test can run instantly, offline, and with full control over both success and failure scenarios.

<img width="435" height="681" alt="image" src="https://github.com/user-attachments/assets/b5b62adf-d857-4619-8923-addfaf1ba339" />

Before each test, we initialized the dependencies so that they can be used in every test.

<img width="486" height="148" alt="image" src="https://github.com/user-attachments/assets/76482a95-ec43-4d45-8180-d6dda5bf2aa2" />

After every test, we would close the mocks so that they don't leak and affect other tests. The goal is to maintain a stable and clean test execution.

<img width="251" height="117" alt="image" src="https://github.com/user-attachments/assets/a8b11d1a-b656-4137-9493-d8ace4c3d71e" />

Test to validate that the EventManager is indeed a singleton.

<img width="651" height="233" alt="image" src="https://github.com/user-attachments/assets/a11b6e9e-45c4-4e41-845e-a08024b1e873" />

Test to make sure that it throws an error if you create an event without being logged into the app.

<img width="702" height="163" alt="image" src="https://github.com/user-attachments/assets/240a1cb3-c2b0-4140-a71d-6e2674af3dfc" />





