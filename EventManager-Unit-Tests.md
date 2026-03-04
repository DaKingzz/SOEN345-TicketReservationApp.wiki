<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventManager Unit Tests</h1>
<h2>Overview</h2>
<p>This page documents the unit tests for the <code>EventManager</code> class, located in <code>com.soen345.ticketreservation.event</code>. These tests verify that event creation, updating, deletion, and retrieval behave correctly under various conditions, including authentication state, admin privileges, and Firestore responses.</p>
<p>Tests are written using <strong>JUnit 5</strong> and <strong>Mockito</strong>, with Firebase Firestore and <code>AuthManager</code> dependencies fully mocked to ensure tests run in isolation without requiring a live Firebase connection.</p>
<hr>
<h2>Test Setup</h2>

Component | Description
-- | --
FirebaseFirestore | Mocked via MockedStatic to intercept static getInstance() calls
AuthManager | Mocked via MockedStatic to intercept static getInstance() calls
EventManager | Instantiated directly with injected mock dependencies via constructor

</body></html><!--EndFragment-->
</body>
</html>