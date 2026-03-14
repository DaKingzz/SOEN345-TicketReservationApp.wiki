| Test ID | Class | Area Tested | Scenario | Expected Result | Test Type |
|---------|-------|-------------|----------|-----------------|-----------|
| AT-01 | RegisterActivity | Initial state | Activity launches | Email section is `VISIBLE` | Instrumented Test |
| AT-02 | RegisterActivity | Initial state | Activity launches | Phone section is `GONE` | Instrumented Test |
| AT-03 | RegisterActivity | Initial state | Activity launches | Action button is `VISIBLE` with label `"Register"` | Instrumented Test |
| AT-04 | RegisterActivity | Tab switching | Phone tab selected | Phone section becomes `VISIBLE`; email section becomes `GONE` | Instrumented Test |
| AT-05 | RegisterActivity | Tab switching | Phone tab selected | Action button label changes to `"Send OTP"` | Instrumented Test |
| AT-06 | RegisterActivity | Tab switching | Phone tab then email tab selected | Email section is `VISIBLE`, phone section is `GONE`, button label is `"Register"` | Instrumented Test |
| AT-07 | RegisterActivity | Email form validation | All fields empty, action button clicked | `name_layout` shows error `"Name is required"` | Instrumented Test |
| AT-08 | RegisterActivity | Email form validation | Name filled; invalid email; valid password | `email_layout` shows error `"Enter a valid email address"` | Instrumented Test |
| AT-09 | RegisterActivity | Email form validation | Name and email filled; password is 3 chars | `password_layout` shows error `"Password must be at least 6 characters"` | Instrumented Test |
| AT-10 | RegisterActivity | Email form validation | Name, email, valid password filled; confirm password differs | `confirm_password_layout` shows error `"Passwords do not match"` | Instrumented Test |
| AT-11 | RegisterActivity | Phone form validation | Phone tab selected; name filled; phone left empty | `phone_layout` shows error `"Include country code, e.g. +15141234567"` | Instrumented Test |
| AT-12 | RegisterActivity | Phone form validation | Phone tab selected; name filled; phone is `"12345"` (too short, no country code) | `phone_layout` shows error `"Include country code, e.g. +15141234567"` | Instrumented Test |
| AT-13 | RegisterActivity | Error clearing | Name error triggered; valid name then invalid email submitted | `name_layout` error is cleared; `email_layout` error is shown | Instrumented Test |