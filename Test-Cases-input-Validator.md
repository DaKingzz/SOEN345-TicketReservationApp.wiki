| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | InputValidator | `isValidEmail()` | Valid emails: `user@example.com`, `user.name+tag@domain.co`, `test@concordia.ca` | Returns `true` for all inputs | Unit Test |
| UT-02 | InputValidator | `isValidEmail()` | Invalid emails: `notanemail`, `@nodomain.com`, `missing@`, `a b@test.com`, `""` | Returns `false` for all inputs | Unit Test |
| UT-03 | InputValidator | `isValidEmail()` | Input is `null` | Returns `false` | Unit Test |
| UT-04 | InputValidator | `isValidPassword()` | Password is exactly 6 characters (`"abc123"`) | Returns `true` | Unit Test |
| UT-05 | InputValidator | `isValidPassword()` | Password is 25 characters | Returns `true` | Unit Test |
| UT-06 | InputValidator | `isValidPassword()` | Password is 5 characters (`"ab1c2"`) | Returns `false` | Unit Test |
| UT-07 | InputValidator | `isValidPassword()` | Password is empty string | Returns `false` | Unit Test |
| UT-08 | InputValidator | `isValidPassword()` | Input is `null` | Returns `false` | Unit Test |
| UT-09 | InputValidator | `passwordsMatch()` | Both passwords are identical (`"secret1"`) | Returns `true` | Unit Test |
| UT-10 | InputValidator | `passwordsMatch()` | Passwords differ only in casing (`"secret1"` vs `"Secret1"`) | Returns `false` | Unit Test |
| UT-11 | InputValidator | `passwordsMatch()` | Confirm password is `null` | Returns `false` | Unit Test |
| UT-12 | InputValidator | `passwordsMatch()` | Both passwords are `null` | Returns `false` | Unit Test |
| UT-13 | InputValidator | `isValidPhoneNumber()` | Valid E.164 numbers: `+15141234567`, `+14385550100`, `+447911123456`, `+33123456789` | Returns `true` for all inputs | Unit Test |
| UT-14 | InputValidator | `isValidPhoneNumber()` | Invalid numbers: `5141234567`, `+1`, `abc`, `""`, `+1234567` | Returns `false` for all inputs | Unit Test |
| UT-15 | InputValidator | `isValidPhoneNumber()` | Input is `null` | Returns `false` | Unit Test |
| UT-16 | InputValidator | `isValidName()` | Normal name with first and last (`"Alice Dupont"`) | Returns `true` | Unit Test |
| UT-17 | InputValidator | `isValidName()` | Empty string | Returns `false` | Unit Test |
| UT-18 | InputValidator | `isValidName()` | Whitespace-only string (`"   "`) | Returns `false` | Unit Test |
| UT-19 | InputValidator | `isValidName()` | Input is `null` | Returns `false` | Unit Test |
| UT-20 | InputValidator | `isValidName()` | Name is 61 characters (exceeds max) | Returns `false` | Unit Test |
| UT-21 | InputValidator | `isValidName()` | Name is exactly 60 characters (boundary) | Returns `true` | Unit Test |
| UT-22 | InputValidator | `isValidOtp()` | 6-digit numeric OTP (`"123456"`) | Returns `true` | Unit Test |
| UT-23 | InputValidator | `isValidOtp()` | 5-digit OTP (`"12345"`) | Returns `false` | Unit Test |
| UT-24 | InputValidator | `isValidOtp()` | OTP contains letters (`"12345a"`) | Returns `false` | Unit Test |
| UT-25 | InputValidator | `isValidOtp()` | Empty string | Returns `false` | Unit Test |
| UT-26 | InputValidator | `isValidOtp()` | Input is `null` | Returns `false` | Unit Test |