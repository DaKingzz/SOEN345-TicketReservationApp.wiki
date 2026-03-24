<html>
<body>
<!--StartFragment--><html><head></head><body>
Test ID | Class | Method Tested | Scenario | Expected Result
-- | -- | -- | -- | --
UT-01 | ReservationAdapter | getItemCount() | Adapter initialized with a list of one reservation | Returns 1
UT-02 | ReservationAdapter | onBindViewHolder() | Valid reservation and event data provided | All TextViews (Name, Category, Location, Date, Quantity) are updated with correct strings
UT-03 | ReservationAdapter | onCreateViewHolder() | Called with a mock ViewGroup parent | Inflates item_reservation layout and returns a non-null ReservationViewHolder

</body></html><!--EndFragment-->
</body>
</html>