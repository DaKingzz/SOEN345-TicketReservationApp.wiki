The EventManager class serves as the data access layer for event-related operations in the ticket reservation app. It acts as a bridge between the application logic and Firebase Firestore, handling creating, updating, deleting, and fetching events(CRUD). It also enforces business rules. It checks whether the current user is logged in and whether they have admin privileges before allowing any write operations.

Many dependencies are mocked to satisfy unit tests since we didn't want to prompt the firebase every build or every time the tests run.
<img width="435" height="681" alt="image" src="https://github.com/user-attachments/assets/b5b62adf-d857-4619-8923-addfaf1ba339" />
