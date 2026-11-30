Replace the whole "category" value of every row with exactly "groceries". The new value is that one lowercase word and nothing else: do not keep any part of the old value. Leave every other column exactly as it is.

Examples of the old category and the new one:
- "bills" -> "groceries"
- "" -> "groceries"
- "USD 85.41" -> "groceries"
- "eating out" -> "groceries"
- "  Movies & Music" -> "groceries"
- "groceries" -> "groceries"

Reply with the JSON array of all rows, in order, every value a string.
