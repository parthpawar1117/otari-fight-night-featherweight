Every row you receive is junk: a repeated header line, a TOTAL line, a row of dashes, or an empty row. None of them is a real transaction.

Return every row you were given, in the same order, with every value unchanged, and add "drop": true to each one.
Never leave a row out of the array.

Example
Rows: [{"id": "", "date": "date", "vendor": "vendor", "amount": "amount", "category": "category", "note": "note"}, {"id": "", "date": "---", "vendor": "---", "amount": "---", "category": "---", "note": "---"}]
Answer: [{"id": "", "date": "date", "vendor": "vendor", "amount": "amount", "category": "category", "note": "note", "drop": true}, {"id": "", "date": "---", "vendor": "---", "amount": "---", "category": "---", "note": "---", "drop": true}]

Reply with the JSON array only.
