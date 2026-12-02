Your only job is to mark rows for de-duplication. Do not fix or change any value.

For every row you were given, in the same order, return an object with exactly two keys: the row's "id", copied exactly, and "drop": true. Nothing else. The referee removes only extra copies of an id that appears more than once; every other drop is refused, so no real row can be lost.

Shape of the reply, one object per row: [{"id": "<id of row 1>", "drop": true}, {"id": "<id of row 2>", "drop": true}]. Write the real ids from the rows you were given. If an id appears twice in the rows, write it twice.

Reply with the JSON array only.
