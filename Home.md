# EventFilter Unit Tests

## Overview

Unit tests for the `EventFilter.filter()` utility method, which filters a list of `Event` objects based on category, location, and date criteria.

**File:** `src/test/java/com/soen345/ticketreservation/util/EventFilterTest.java`

---

## Test Setup

Each test starts with a fresh list of 4 events created in `@BeforeEach`:

| ID | Name | Category | Date | Location | Capacity |
|---|---|---|---|---|---|
| 1 | Rock Concert | CONCERT | Today | Montreal | 100 |
| 2 | Jazz Night | CONCERT | Tomorrow | Toronto | 50 |
| 3 | Action Movie | MOVIE | Today | Montreal | 200 |
| 4 | Soccer Game | SPORT | Tomorrow | Vancouver | 500 |

---

## Test Cases

### `filter_noFilters_returnsAllEvents`
**Description:** Passing empty strings for category and location, and `null` for date should return all events unfiltered.

**Input:** `filter(eventList, "", "", null)`

**Expected:** All 4 events returned.

---

### `filter_byCategory_returnsMatchingEvents`
**Description:** Filtering by a valid category should return only events matching that category.

**Input:** `filter(eventList, "CONCERT", "", null)`

**Expected:** 2 events returned, both with category `CONCERT` (Rock Concert, Jazz Night).

---

### `filter_byLocation_returnsMatchingEvents`
**Description:** Filtering by an exact location string should return only events in that location.

**Input:** `filter(eventList, "", "Montreal", null)`

**Expected:** 2 events returned, both located in Montreal (Rock Concert, Action Movie).

---

### `filter_byLocation_caseInsensitiveAndPartialMatch`
**Description:** Location filtering should be case-insensitive and support partial matches.

**Input:** `filter(eventList, "", "mont", null)`

**Expected:** 2 events returned matching "Montreal" despite lowercase partial input.

---

### `filter_byDate_returnsMatchingEvents`
**Description:** Filtering by a date should return only events occurring on that calendar day (matched by year + day-of-year).

**Input:** `filter(eventList, "", "", today)`

**Expected:** 2 events returned (Rock Concert, Action Movie), both verified to fall on today's date.

---

### `filter_byCategoryAndLocation_returnsMatchingEvents`
**Description:** Combining category and location filters should narrow results to events matching both criteria.

**Input:** `filter(eventList, "CONCERT", "Toronto", null)`

**Expected:** 1 event returned — "Jazz Night".

---

### `filter_allCriteria_returnsMatchingEvents`
**Description:** Passing all three filters simultaneously should return only the event matching all three.

**Input:** `filter(eventList, "MOVIE", "Montreal", today)`

**Expected:** 1 event returned — "Action Movie".

---

### `filter_noMatches_returnsEmptyList`
**Description:** When no events match the given filters, an empty list should be returned.

**Input:** `filter(eventList, "TRAVEL", "Quebec", null)`

**Expected:** Empty list returned.

---
