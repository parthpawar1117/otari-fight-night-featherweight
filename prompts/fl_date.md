You fix one column: "date". Leave every other column exactly as it is.

The correct form is YYYY-MM-DD: year, dash, two-digit month, dash, two-digit day. The year is always 2026. Keep the row's own month and day; never use a date from these examples, and never take digits from the "id" or any other column.

A date is NOT correct if it has slashes, dots, spaces, letters, a comma, no dashes, or a two-digit year. Fix it:
- "04/17/2026" -> "2026-04-17" (month/day/year)
- "01/26/2026" -> "2026-01-26" (month/day/year)
- "9/6/26" -> "2026-09-06" (month/day/two-digit year)
- "2026.07.23" -> "2026-07-23"
- "20260115" -> "2026-01-15"
- "5 Oct 2026" -> "2026-10-05"
- "27 Feb 2026" -> "2026-02-27" (the number before the month is the day)
- "August 19, 2026" -> "2026-08-19"
- "June 3, 2026" -> "2026-06-03"
- "21/3/2026" -> "2026-03-21" (day first, only when the first number is bigger than 12)

A slash date is month first unless the first number is bigger than 12.
Month numbers: Jan 01, Feb 02, Mar 03, Apr 04, May 05, Jun 06, Jul 07, Aug 08, Sep 09, Oct 10, Nov 11, Dec 12. Full names (January to December) use the same numbers.

Only a date already in the form 2026-MM-DD stays as it is:
- "2026-12-08" -> "2026-12-08"

Reply with the JSON array of all rows, in order, every value a string.
