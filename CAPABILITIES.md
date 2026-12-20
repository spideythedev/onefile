# Capabilities

This file tracks the tools currently included in `index.html`.

| ID | Tool | Input | Expected behaviour |
| --- | --- | --- | --- |
| character-count | Character count | Text | Counts UTF-16 code units |
| word-count | Word count | Text | Counts whitespace-separated words |
| line-count | Line count | Text | Counts lines |
| reverse-text | Reverse text | Text | Reverses Unicode code points |
| uppercase | Uppercase | Text | Converts text to uppercase |
| lowercase | Lowercase | Text | Converts text to lowercase |
| title-case | Title case | Text | Capitalizes the first character of each whitespace-delimited word |
| trim | Trim whitespace | Text | Removes surrounding whitespace |
| slug | Make a slug | Text | Normalizes text into a URL-friendly slug |
| json-format | Format JSON | JSON | Parses and pretty-prints JSON |
| json-minify | Minify JSON | JSON | Parses and compacts JSON |
| base64-encode | Base64 encode | Text | Encodes UTF-8 text |
| base64-decode | Base64 decode | Base64 | Decodes UTF-8 text |
| url-encode | URL encode | Text | Applies URI component encoding |
| url-decode | URL decode | Encoded text | Decodes a URI component |
| html-escape | Escape HTML | Text | Escapes five HTML-sensitive characters |
| unique-lines | Remove duplicate lines | Text | Keeps the first occurrence of each line |
| sort-lines | Sort lines | Text | Sorts lines using the browser locale |
| number-sum | Add numbers | Numbers | Adds comma- or whitespace-separated numbers |
| average | Average numbers | Numbers | Calculates the arithmetic mean |
| hex-color | Check hex colour | Text | Checks 3- or 6-digit hexadecimal colour notation |
| unix-time | Unix timestamp to date | Seconds | Converts seconds since the Unix epoch to ISO 8601 |
| date-to-iso | Current date (UTC) | None | Returns the current UTC date and time |

| byte-count | UTF-8 byte count | Text | Counts encoded UTF-8 bytes |
| sentence-count | Sentence count | Text | Counts sentence-like segments ending in . ! or ? |
| remove-blank-lines | Remove blank lines | Text | Removes lines containing only whitespace |
| duplicate-words | Find repeated words | Text | Lists repeated words once, in first-repeat order |
| json-validate | Validate JSON | JSON | Parses JSON and reports whether it is valid |
| binary-encode | Text to binary | Text | Encodes UTF-8 bytes as 8-bit binary groups |
| binary-decode | Binary to text | 8-bit binary groups | Decodes UTF-8 bytes |
| unix-now | Current Unix timestamp | None | Returns current Unix time in seconds |

## Counting note

The table currently lists 31 tools. That is a development inventory, not an independently verified record count. The built-in checks are useful while developing, but an external auditor is still needed before making stronger claims.
