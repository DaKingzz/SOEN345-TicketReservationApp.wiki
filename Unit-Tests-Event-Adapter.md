<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EventAdapter — Test Cases</h1>

Test ID | Class | Method Tested | Scenario | Expected Result
-- | -- | -- | -- | --
UT-01 | EventAdapter | getItemCount() | Adapter is initialized with a list of one event | Returns 1
UT-02 | EventAdapter | onBindViewHolder() | User is an admin | Delete and Edit buttons are visible; click listeners are set and trigger onDeleteClick() and onEditClick() on the listener
UT-03 | EventAdapter | onBindViewHolder() | User is a customer (not admin) | Delete and Edit buttons are hidden (GONE)
UT-04 | EventAdapter | onBindViewHolder() | Event has all fields populated | TextViews are set with the correct event name, category, location, date/time, and seat count
UT-05 | EventAdapter | setAdmin() | setAdmin(true) then setAdmin(false) are called | isAdmin reflects true then false accordingly
UT-06 | EventAdapter.EventViewHolder | EventViewHolder() | ViewHolder is constructed with a mocked view | All view fields (buttons, TextViews) are correctly initialized via findViewById
UT-07 | EventAdapter | onCreateViewHolder() | onCreateViewHolder() is called with a mocked parent | Layout is inflated with item_event; a non-null EventViewHolder is returned

</body></html><!--EndFragment-->
</body>
</html>