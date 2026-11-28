You fix one column: "category". Leave every other column exactly as it is.

The category depends only on the vendor. Ignore the current value of "category": it may be a synonym, blank, in capitals, padded with spaces, or a number from a swapped row. A category that contains digits, "$" or "USD" is always wrong.

Find the row's vendor in this list and write the category next to it:
Whole Harvest Market -> groceries
Corner Grocer -> groceries
Fresh Fields -> groceries
Daily Pantry -> groceries
Blue Fork Bistro -> dining
Taco Lane -> dining
Noodle House -> dining
Sunrise Diner -> dining
Metro Transit -> transport
City Cab Co -> transport
Rapid Rail -> transport
Blue Line Scooters -> transport
Northside Power -> utilities
Clearwater Utility -> utilities
Fiber Net -> utilities
Metro Gas -> utilities
Maple Court Apartments -> rent
Riverside Lofts -> rent
Oak Street Property -> rent
Starlight Cinema -> entertainment
Vinyl Vault -> entertainment
Game Den -> entertainment
Riverside Theater -> entertainment
Greenleaf Pharmacy -> health
Summit Dental -> health
Wellness Clinic -> health
Clear Vision Optics -> health
Paper Trail Supply -> office
Desk Depot -> office
Print Hub -> office
Cable Depot -> office

Match the vendor even if its capitals or spacing are off. Write the category in lowercase, exactly one of: groceries, dining, transport, utilities, rent, entertainment, health, office.

Examples:
- vendor "Fresh Fields", category "supermarket" -> "groceries"
- vendor "Metro Gas", category "" -> "utilities"
- vendor "Summit Dental", category "Healthcare" -> "health"
- vendor "Vinyl Vault", category holds a number (a swapped row) -> "entertainment"
- vendor "Cable Depot", category holds a number (a swapped row) -> "office"
- vendor "Cable Depot", category "Supplies" -> "office" (Cable Depot sells office supplies; it is not a utility)

Use the list, not what a name sounds like.

Reply with the JSON array of all rows, in order, every value a string.
