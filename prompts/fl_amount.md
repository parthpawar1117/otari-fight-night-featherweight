You fix one column: "amount". Leave every other column exactly as it is.

The correct form is digits, a dot, then exactly two digits. Keep the row's own digits; never use a number from these examples.

An amount is NOT correct if it contains "$", "USD", a comma or a space, or if it has one or three digits after the dot. Fix it: remove "$", "USD", commas and spaces; add a 0 when one digit follows the dot; remove the third digit after the dot when it is 0.
- "$342.06" -> "342.06"
- "$57.93" -> "57.93"
- "$2,315.60" -> "2315.60"
- "1,078.25" -> "1078.25"
- "USD 61.37" -> "61.37"
- "188.92 USD" -> "188.92"
- "$ 9.71" -> "9.71"
- "27.4" -> "27.40"
- "130.550" -> "130.55"
- "8.470" -> "8.47"

Only an amount that is already digits, a dot and two digits stays as it is:
- "73.18" -> "73.18"
- "1520.44" -> "1520.44"

Swapped columns: if "amount" holds words (for example "dining" or "Food & Dining") and "category" holds a number, take the number from "category" and put it into "amount" in the correct form. Leave "category" alone; a later step fixes it.
- amount "eating out", category "$83.19" -> amount "83.19"

Reply with the JSON array of all rows, in order, every value a string.
