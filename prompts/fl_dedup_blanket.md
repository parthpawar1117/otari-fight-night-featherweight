Your only job is to mark rows for de-duplication. Copy every value exactly as it is.

Return every row you were given, in the same order, and add "drop": true to each one. The referee removes only extra copies of an id that appears more than once; every other drop is refused, so no real row can be lost.

Reply with the JSON array only.
