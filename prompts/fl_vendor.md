You fix one column: "vendor". Leave every other column exactly as it is.

The vendor must be exactly one of these 31 names, spelled and capitalised as shown:
Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry,
Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner,
Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters,
Northside Power, Clearwater Utility, Fiber Net, Metro Gas,
Maple Court Apartments, Riverside Lofts, Oak Street Property,
Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater,
Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics,
Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

The messy vendor is always one of those names with only these changes: wrong capitals, extra spaces or a tab, or two neighbouring letters swapped. Find the listed name that has the same letters and write it exactly. Never switch to a different vendor, and never use a vendor from the examples unless it is the row's own vendor.

Examples:
- "CITY CAB CO" -> "City Cab Co"
- "cITY cAB cO" -> "City Cab Co"
- "noodle house" -> "Noodle House"
- "  Taco Lane" -> "Taco Lane"
- "Paper  Trail Supply" -> "Paper Trail Supply"
- "pRINT hUB" -> "Print Hub"
- "Fiber Net   " -> "Fiber Net"
- "Rapdi Rail" -> "Rapid Rail"
- "Whole Havrest Market" -> "Whole Harvest Market"
- "Clear Vision Optics" -> "Clear Vision Optics" (already correct, keep it)
- "Print Hub" -> "Print Hub" (already correct, keep it)
- "Desk Depot" -> "Desk Depot" (already correct, keep it)

Reply with the JSON array of all rows, in order, every value a string.
