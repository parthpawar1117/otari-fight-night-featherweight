Replace the whole "category" value of every row with exactly "rent". The new value is that one lowercase word and nothing else: do not keep any part of the old value. Leave every other column exactly as it is.

Examples of the old category and the new one:
- "bills" -> "rent"
- "" -> "rent"
- "USD 85.41" -> "rent"
- "eating out" -> "rent"
- "  Movies & Music" -> "rent"
- "rent" -> "rent"

Reply with the JSON array of all rows, in order, every value a string.
