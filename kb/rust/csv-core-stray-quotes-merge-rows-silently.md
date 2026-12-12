---
tech: rust
tags: [csv, csv-core, parsing, import, data-loss, quotes]
severity: high
---
# csv / csv-core: an unclosed quote silently merges rows, and the result can have the right number of fields

## PROBLEM
The parser is lenient: a quote inside an unquoted field, or text after a closing
quote, is accepted as data. So an unclosed quote runs on to the next quote anywhere
later in the file, and the rows in between become part of one field. If that later
quote belongs to a quoted field, the merged row can have exactly the expected number
of columns. No error is returned, and a field-count check passes.

In a password import this saved one login with the next login's whole line as its
password and dropped the next login without listing it. Counting quotes at the end of
the file does not help, because the count is even again.

## WRONG
```rust
// name,url,username,password,note
// a,https://a.example/,bob,"open
// b,https://b.example/,carol,"two",
if fields.len() != header.len() {
    return Err(BadRow); // never reached: the two lines read as one row of five fields
}
```

## RIGHT
```rust
/// Run on the raw bytes of each record. Every quote must open a field at its
/// start, close one before a delimiter, or be doubled.
fn quotes_are_sound(row: &[u8]) -> bool {
    let mut bytes = row.iter().peekable();
    let (mut field_start, mut quoted) = (true, false);
    while let Some(byte) = bytes.next() {
        if quoted && *byte == b'"' {
            match bytes.peek() {
                Some(b'"') => { bytes.next(); }
                None | Some(b',' | b'\r' | b'\n') => quoted = false,
                Some(_) => return false,
            }
        } else if *byte == b'"' {
            if !field_start { return false; }
            quoted = true;
        }
        field_start = !quoted && *byte == b',';
    }
    !quoted
}
```

## NOTES
- Seen with `csv-core` 0.1.13, which is also the parser inside the `csv` crate.
- Tell the user that rows after the bad one may be missing too, above all when the
  next step offers to delete the source file.
- Strip a UTF-8 byte order mark first, or a quoted first header looks like a stray quote.
- `csv-core` ends a record at the CR of a CRLF. The LF arrives at the front of the
  next record's bytes, so skip leading line breaks before checking a row or counting lines.
