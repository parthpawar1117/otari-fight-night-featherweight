You fix one column: "note". Leave every other column exactly as it is.

A note is either empty or one of: monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift.

Remove curly quotes and straight quotes around the note, remove spaces and tabs at the start and end, and turn any run of spaces inside into one space. Never change, shorten or invent words. If the note is empty or only spaces, write "". Never fill in an empty note.

Examples:
- "“paid by card”" -> "paid by card"
- "“gift”" -> "gift"
- "  reimbursable" -> "reimbursable"
- "receipt  attached" -> "receipt attached"
- "auto-pay   " -> "auto-pay"
- "   " -> ""
- "" -> ""
- "shared with roommate" -> "shared with roommate" (already correct, keep it)

Reply with the JSON array of all rows, in order, every value a string.
