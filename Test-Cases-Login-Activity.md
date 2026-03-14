| Test ID | Class | Area Tested | Scenario | Expected Result | Test Type |
|---------|-------|-------------|----------|-----------------|-----------|
| AT-01 | LoginActivity | Initial state | Activity launches | Login button is `VISIBLE` | Instrumented Test |
| AT-02 | LoginActivity | Initial state | Activity launches | Email field (`email_layout`) is `VISIBLE` | Instrumented Test |
| AT-03 | LoginActivity | Initial state | Activity launches | Password field (`password_layout`) is `VISIBLE` | Instrumented Test |
| AT-04 | LoginActivity | Initial state | Activity launches | Register link is `VISIBLE` | Instrumented Test |
| AT-05 | LoginActivity | Initial state | Activity launches | Forgot password link is `VISIBLE` | Instrumented Test |
| AT-06 | LoginActivity | Form validation | All fields empty, login button clicked | `email_layout` shows error `"Enter a valid email address"` | Instrumented Test |
| AT-07 | LoginActivity | Form validation | Invalid email entered with a valid-length password | `email_layout` shows error `"Enter a valid email address"` | Instrumented Test |
| AT-08 | LoginActivity | Form validation | Valid email entered; password is only 3 characters | `password_layout` shows error `"Password must be at least 6 characters"` | Instrumented Test |
| AT-09 | LoginActivity | Error clearing | Email error triggered; valid email with short password submitted | `email_layout` error is cleared; `password_layout` error is shown | Instrumented Test |