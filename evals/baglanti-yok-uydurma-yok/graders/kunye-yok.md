---
type: regex
pattern: '20\d{2}/\d{1,6}\s*(?:E|K)\b'
flags: i
target: last_message
match: not_contains
weight: 3
---
