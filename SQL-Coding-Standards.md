TABLE OF CONTENTS
-----------------

1. [CODE STYLING](#code-styling)
1. [NAMING CONVENTIONS](#naming-conventions)
1. [EXAMPLES](#examples)

## Code Styling

Long SQL queries shall be separated on multiple lines.

Short SQL queries may be on a single line.

All SQL keywords shall be uppercase.

Aliases shall be used to refer to any columns whenever multiple tables are
joined in an SQL query. They shall be using the `tbl_name AS alias_name`
syntax. No table aliases shall be used for single-table queries.

The primary SQL keywords should be at the same indentation level unless
part of a JOIN or other complex statement.

Use indents as appropriate to aid readability.

The SQL keywords `JOIN`, `RIGHT JOIN`, `LEFT JOIN` must be indented once from
the `SELECT` statement.

The SQL keyword `AND` must be indented once from the `WHERE` (and similar)
statements.

The "not equal to" operator `!=` must be used instead of the alternative
operator `<>`.

## NAMING CONVENTIONS

All SQL keywords shall be written in all UPPERCASE.

All SQL table names shall be written in `lowercase_with_underscores`.

All SQL column names shall be written in `CamelCase` with a leading
uppercase letter.

All automatically-incremented ID columns shall be named `ID`, while the
other columns for Identification numbers shall have names like `RequestID`, `TorrentID`,
etc.

## Examples
```
	SELECT
		r.ID, e.EditionID, r.Title, r.Year, r.CatalogueNumber,
		l.Name AS Label, r.LabelID, r.Image, r.MusicBrainzID
	FROM releases AS r
		JOIN editions AS e ON e.ReleaseID = r.ID
		LEFT JOIN labels AS l ON l.ID = r.LabelID
	WHERE r.ID IN ($ReleaseIDsSQL)
	ORDER BY e.EditionID, r.Year ASC
```
```
	SELECT SQL_CALC_FOUND_ROWS c.ID, c.Subject, cu.Unread, cu.Sticky,
		cu.ForwardedTo, cu2.UserID, cu.ReceivedDate AS Date
	FROM pm_conversations AS c
		LEFT JOIN pm_conversations_users AS cu ON cu.ConvID = c.ID
			AND cu.UserID = '1'
		LEFT JOIN pm_conversations_users AS cu2 ON cu2.ConvID = c.ID
			AND cu2.UserID != '1'
			AND cu2.ForwardedTo = 0
		LEFT JOIN users_main AS um ON um.ID = cu2.UserID
	WHERE um.Username LIKE 'test'
		AND cu.InInbox = '1'
	GROUP BY c.ID
	ORDER BY cu.Sticky, Date DESC
	LIMIT 25
```
```
	SELECT RequestID AS ID, UserID FROM bookmarks_requests
```
