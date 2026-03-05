# AuthManager Test Cases

| Test ID | Class | Method Tested | Scenario | Expected Result |
|---------|-------|---------------|----------|-----------------|
| UT-01 | `AuthManager` | `getInstance()` | Called multiple times | Returns the same singleton instance every time |
| UT-02 | `AuthManager` | `isLoggedIn()` | Firebase has a current authenticated user | Returns `true` |
| UT-03 | `AuthManager` | `isLoggedIn()` | Firebase has no current user (null) | Returns `false` |
| UT-04 | `AuthManager` | `logout()` | Called on an active session | Delegates to `FirebaseAuth.signOut()` |
| UT-05 | `AuthManager` | `loginWithEmail()` | Auth task completes successfully | `AuthCallback.onSuccess()` is invoked |
| UT-06 | `AuthManager` | `loginWithEmail()` | Auth task fails with server error message | `AuthCallback.onFailure()` is invoked with the server error message |
| UT-07 | `AuthManager` | `registerWithEmail()` | Auth task succeeds and user is saved to Firestore | `AuthCallback.onSuccess()` is invoked after Firestore write completes |
| UT-08 | `AuthManager` | `registerWithEmail()` | Auth task fails (e.g., email already in use) | `AuthCallback.onFailure()` is invoked with the server error message |
| UT-09 | `AuthManager` | `registerWithEmail()` | Auth task succeeds but `getCurrentUser()` returns null | `AuthCallback.onFailure()` is invoked with a message containing "could not retrieve user" |
| UT-10 | `AuthManager` | `sendPasswordResetEmail()` | Reset email task completes successfully | `AuthCallback.onSuccess()` is invoked |
| UT-11 | `AuthManager` | `sendPasswordResetEmail()` | Reset email task fails (e.g., no user record) | `AuthCallback.onFailure()` is invoked with the server error message |
| UT-12 | `AuthManager` | `checkAdminStatus()` | No user is currently logged in | Callback receives `false` without making a Firestore call |
| UT-13 | `AuthManager` | `checkAdminStatus()` | Logged-in user's Firestore document has `role = "admin"` | Callback receives `true` |
| UT-14 | `AuthManager` | `checkAdminStatus()` | Logged-in user's Firestore document has `role = "customer"` | Callback receives `false` |
| UT-15 | `AuthManager` | `checkAdminStatus()` | Logged-in user's Firestore document does not exist | Callback receives `false` |
| UT-16 | `AuthManager` | `checkAdminStatus()` | Firestore read fails with a network error | Callback receives `false` |
| UT-17 | `AuthManager` | `saveUserToFirestore()` | Firestore `set()` completes successfully | `AuthCallback.onSuccess()` is invoked |
| UT-18 | `AuthManager` | `saveUserToFirestore()` | Firestore `set()` fails with a write error | `AuthCallback.onFailure()` is invoked with the error message |
| UT-19 | `AuthManager` | `getUserFromFirestore()` | Firestore document exists for the given UID | Callback receives the deserialized `User` object |
| UT-20 | `AuthManager` | `getUserFromFirestore()` | Firestore document does not exist for the given UID | Callback receives `null` |
| UT-21 | `AuthManager` | `getUserFromFirestore()` | Firestore read fails with an error | Callback receives `null` |
