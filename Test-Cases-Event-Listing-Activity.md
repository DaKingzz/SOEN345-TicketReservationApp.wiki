| Test ID | Class | Area Tested | Scenario | Expected Result | Test Type |
|---------|-------|-------------|----------|-----------------|-----------|
| AT-01 | EventListingActivity | Initial state | Activity launches after sign-in | `rvEvents` RecyclerView is `VISIBLE` | Instrumented Test |
| AT-02 | EventListingActivity | Initial state | Activity launches after sign-in | `chipGroupFilters` is `VISIBLE` | Instrumented Test |
| AT-03 | EventListingActivity | Initial state | Activity launches after sign-in | Concert, Movie, Sport, and Travel chips are all `VISIBLE` | Instrumented Test |
| AT-04 | EventListingActivity | Initial state | Activity launches after sign-in | Location filter field is `VISIBLE` and enabled | Instrumented Test |
| AT-05 | EventListingActivity | Initial state | Activity launches after sign-in | Date filter button is `VISIBLE` and enabled | Instrumented Test |
| AT-06 | EventListingActivity | Category filter | Concert chip clicked | `rvEvents` remains `VISIBLE` | Instrumented Test |
| AT-07 | EventListingActivity | Category filter | Movie chip clicked | `rvEvents` remains `VISIBLE` | Instrumented Test |
| AT-08 | EventListingActivity | Category filter | Sport chip clicked | `rvEvents` remains `VISIBLE` | Instrumented Test |
| AT-09 | EventListingActivity | Category filter | Travel chip clicked | `rvEvents` remains `VISIBLE` | Instrumented Test |
| AT-10 | EventListingActivity | Location filter | `"Montreal"` typed into location field | Field text is `"Montreal"` and `rvEvents` remains `VISIBLE` | Instrumented Test |
| AT-11 | EventListingActivity | Location filter | Location field set to `"Montreal"` then cleared | `rvEvents` remains `VISIBLE` after clearing | Instrumented Test |
| AT-12 | EventListingActivity | Combined filter | Concert chip clicked and `"Montreal"` typed into location field | `rvEvents` remains `VISIBLE` | Instrumented Test |