

| Test ID | Class | Method Tested | Scenario | Expected Result |
|:---|:---|:---|:---|:---|
| **UT-01** | `EmailManager` | `getInstance()` | Called multiple times | Returns the same singleton instance every time |
| **UT-02** | `EmailManager` | `sendConfirmation()` | Valid email, event name, and quantity provided | `documentReference.set()` is called with a map containing the email details |