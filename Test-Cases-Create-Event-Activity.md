| Test ID | Class | Area Tested | Scenario | Expected Result | Test Type |
|---------|-------|-------------|----------|-----------------|-----------|
| AT-01 | CreateEventActivity | Initial state | Activity launches | Header, event name, category, location, date, time, capacity fields, and create button are all `VISIBLE` | Instrumented Test |
| AT-02 | CreateEventActivity | Field input | Text is set on name, location, and capacity fields | Each field's `getText()` returns the value that was set | Instrumented Test |
| AT-03 | CreateEventActivity | Category dropdown | Activity launches | `etCategory` adapter is non-null and contains at least one item | Instrumented Test |
| AT-04 | CreateEventActivity | Category dropdown | A category string is set on the `AutoCompleteTextView` | `getText()` returns the selected category | Instrumented Test |
| AT-05 | CreateEventActivity | Date picker | `etEventDate` field is clicked | A `MaterialDatePicker` fragment is added to the fragment manager with tag `"DATE_PICKER"` | Instrumented Test |
| AT-06 | CreateEventActivity | Time picker | `etEventTime` field is clicked | A `MaterialTimePicker` fragment is added to the fragment manager with tag `"TIME_PICKER"` | Instrumented Test |
| AT-07 | CreateEventActivity | Validation | Create button clicked with all fields empty | Activity remains on screen (admin header stays `VISIBLE`); no navigation occurs | Instrumented Test |