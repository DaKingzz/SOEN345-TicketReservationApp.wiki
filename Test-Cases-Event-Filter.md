| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | EventFilter | `filter()` | No filters applied (all empty / null) | Returns all 4 events | Unit Test |
| UT-02 | EventFilter | `filter()` | Filter by category `CONCERT` | Returns the 2 concert events only | Unit Test |
| UT-03 | EventFilter | `filter()` | Filter by location `"Montreal"` (exact match) | Returns the 2 Montreal events only | Unit Test |
| UT-04 | EventFilter | `filter()` | Filter by location `"mont"` (case-insensitive partial match) | Returns the 2 Montreal events | Unit Test |
| UT-05 | EventFilter | `filter()` | Filter by today's date | Returns the 2 events scheduled for today | Unit Test |
| UT-06 | EventFilter | `filter()` | Filter by category `CONCERT` and location `"Toronto"` | Returns only `"Jazz Night"` (1 event) | Unit Test |
| UT-07 | EventFilter | `filter()` | Filter by all three criteria: category `MOVIE`, location `"Montreal"`, today's date | Returns only `"Action Movie"` (1 event) | Unit Test |
| UT-08 | EventFilter | `filter()` | Filter by category `TRAVEL` and location `"Quebec"` (no matching events) | Returns an empty list | Unit Test |