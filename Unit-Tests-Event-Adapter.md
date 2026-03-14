<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventAdapter — Test Cases</h1>

| Test ID | Class | Method Tested | Scenario | Expected Result | Test Type |
|---------|-------|---------------|----------|-----------------|-----------|
| UT-01 | EventAdapter | `getItemCount()` | Adapter initialized with a list of one event | Returns `1` | Unit Test |
| UT-02 | EventAdapter | `setAdmin()` | Called with `true` then `false` | `isAdmin` field reflects the updated value each time | Unit Test |
| UT-03 | EventAdapter | `onBindViewHolder()` | Adapter is in admin mode | Delete and edit buttons are set to `VISIBLE` and their click listeners are wired to the interaction listener | Unit Test |
| UT-04 | EventAdapter | `onBindViewHolder()` | Adapter is in customer mode | Delete and edit buttons are set to `GONE` | Unit Test |
| UT-05 | EventAdapter | `onBindViewHolder()` | Event has all fields populated | All `TextView`s are set with the correct event data (name, category, location, date, seats) | Unit Test |
| UT-06 | EventAdapter | `EventViewHolder()` | Constructor called with a fully stubbed `View` | All `ViewHolder` fields are initialized by calling `findViewById` with the correct resource IDs | Unit Test |
| UT-07 | EventAdapter | `onCreateViewHolder()` | Called with a mock `ViewGroup` parent | Inflates `R.layout.item_event` using `LayoutInflater.from(context)` and returns a non-null `EventViewHolder` | Unit Test |
</body></html><!--EndFragment-->
</body>
</html>