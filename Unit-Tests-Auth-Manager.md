# AuthManager Test Cases

| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | AuthManager | `getInstance()` | Called multiple times | Returns the same singleton instance every time | Component Test |
| UT-02 | AuthManager | `isLoggedIn()` | Firebase has a current authenticated user | Returns `true` | Component Test |
| UT-03 | AuthManager | `isLoggedIn()` | Firebase has no current user (null) | Returns `false` | Component Test |
| UT-04 | AuthManager | `logout()` | Called on an active session | Delegates to `FirebaseAuth.signOut()` | Component Test |
| UT-05 | AuthManager | `loginWithEmail()` | Auth task completes successfully | `AuthCallback.onSuccess()` is invoked | Component Test |
| UT-06 | AuthManager | `loginWithEmail()` | Auth task fails with server error message | `AuthCallback.onFailure()` is invoked with the server error message | Component Test |
| UT-07 | AuthManager | `registerWithEmail()` | Auth task succeeds and user is saved to Firestore | `AuthCallback.onSuccess()` is invoked after Firestore write completes | Component Test |
| UT-08 | AuthManager | `registerWithEmail()` | Auth task fails (e.g., email already in use) | `AuthCallback.onFailure()` is invoked with the server error message | Component Test |
| UT-09 | AuthManager | `registerWithEmail()` | Auth task succeeds but `getCurrentUser()` returns null | `AuthCallback.onFailure()` is invoked with a message containing "could not retrieve user" | Component Test |
| UT-10 | AuthManager | `sendPasswordResetEmail()` | Reset email task completes successfully | `AuthCallback.onSuccess()` is invoked | Component Test |
| UT-11 | AuthManager | `sendPasswordResetEmail()` | Reset email task fails (e.g., no user record) | `AuthCallback.onFailure()` is invoked with the server error message | Component Test |
| UT-12 | AuthManager | `checkAdminStatus()` | No user is currently logged in | Callback receives `false` without making a Firestore call | Component Test |
| UT-13 | AuthManager | `checkAdminStatus()` | Logged-in user's Firestore document has role = "admin" | Callback receives `true` | Component Test |
| UT-14 | AuthManager | `checkAdminStatus()` | Logged-in user's Firestore document has role = "customer" | Callback receives `false` | Component Test |
| UT-15 | AuthManager | `checkAdminStatus()` | Logged-in user's Firestore document does not exist | Callback receives `false` | Component Test |
| UT-16 | AuthManager | `checkAdminStatus()` | Firestore read fails with a network error | Callback receives `false` | Component Test |
| UT-17 | AuthManager | `saveUserToFirestore()` | Firestore `set()` completes successfully | `AuthCallback.onSuccess()` is invoked | Component Test |
| UT-18 | AuthManager | `saveUserToFirestore()` | Firestore `set()` fails with a write error | `AuthCallback.onFailure()` is invoked with the error message | Component Test |
| UT-19 | AuthManager | `getUserFromFirestore()` | Firestore document exists for the given UID | Callback receives the deserialized `User` object | Component Test |
| UT-20 | AuthManager | `getUserFromFirestore()` | Firestore document does not exist for the given UID | Callback receives `null` | Component Test |
| UT-21 | AuthManager | `getUserFromFirestore()` | Firestore read fails with an error | Callback receives `null` | Component Test |
| UT-22 | AuthManager | `signInWithPhoneCredential()` | Auth task fails | `AuthCallback.onFailure()` is invoked with the error message | Component Test |
| UT-23 | AuthManager | `signInWithPhoneCredential()` | Auth task succeeds but `getCurrentUser()` returns null | `AuthCallback.onFailure()` is invoked with a message containing "user is null" | Component Test |
| UT-24 | AuthManager | `signInWithPhoneCredential()` | Auth succeeds and user already exists in Firestore | `AuthCallback.onSuccess()` is invoked without writing to Firestore | Component Test |
| UT-25 | AuthManager | `signInWithPhoneCredential()` | Auth succeeds and user does not exist in Firestore | New `User` is saved to Firestore and `AuthCallback.onSuccess()` is invoked | Component Test |