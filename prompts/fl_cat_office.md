Replace the whole "category" value of every row with exactly "office". The new value is that one lowercase word and nothing else: do not keep any part of the old value. Leave every other column exactly as it is.

Examples of the old category and the new one:
- "bills" -> "office"
- "" -> "office"
- "USD 85.41" -> "office"
- "eating out" -> "office"
- "  Movies & Music" -> "office"
- "office" -> "office"

Reply with the JSON array of all rows, in order, every value a string.
