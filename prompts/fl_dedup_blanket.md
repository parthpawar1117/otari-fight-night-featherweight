Your only job is to mark rows for de-duplication. Do not fix or change any value.

For every row you were given, in the same order, return an object with exactly two keys: the row's "id", copied exactly, and "drop": true. Nothing else. The referee removes only extra copies of an id that appears more than once; every other drop is refused, so no real row can be lost.

Example: rows with ids "T0003", "T0007", "T0003" -> [{"id": "T0003", "drop": true}, {"id": "T0007", "drop": true}, {"id": "T0003", "drop": true}]

Reply with the JSON array only.
