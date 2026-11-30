# Cue Timestamp Export schema 1.0

## `cues.csv` and `cues.jsonl`

CSV is UTF-8 with a header, CRLF record separators and standard doubled-quote escaping. JSONL is UTF-8, one object per line with no enclosing array. Both use this field order:

| Field | Meaning |
| --- | --- |
| `source_file` | Original basename (no full path); keep batches distinct if combining exports. |
| `cue_id` | Source cue ID (string, outer whitespace trimmed), or the ordinal as a string when no ID exists. IDs need not be unique. |
| `cue_ordinal` | 1-based cue position in source order, counting rejected cue blocks but not VTT header, NOTE, STYLE or REGION blocks. |
| `start_ms`, `end_ms` | Safe integers, exact milliseconds from the subtitle timestamps. `end_ms` must exceed `start_ms`. |
| `start_timestamp`, `end_timestamp` | Exact original timecode tokens: retain comma/dot, hours or short form. |
| `text` | Cue dialogue with supported markup stripped, common entities decoded and whitespace collapsed. |
| `qc_flags` | JSONL array; in CSV a pipe-separated string, empty if none. `overlap` means the start is earlier than the immediately preceding accepted cue's end in this file, in source order. Not an all-pairs overlap detector. |

Values are not rewritten for spreadsheets. Import untrusted CSV as text with formula evaluation disabled, use a plain text/CSV reader, or use JSONL. Specify text types for identifiers and timestamp strings to avoid automatic spreadsheet conversions.

## `rejects.csv`

`source_file,line_number,raw_header,reason,raw_snippet`.

- `line_number` is the 1-based source timing line (or best candidate in a malformed block).
- `raw_header` is the source line as read; `raw_snippet` is the complete source block with newline normalization. CSV cells can contain newlines.
- Reason codes: `malformed_timing` (unparseable/missing timing), `invalid_duration` (end <= start), `empty_text` (no dialogue after cleaning), and `no_cues` (file-level issue, line 1, no header/snippet). When multiple errors apply, the first in that order wins.

## `qc-summary.json`

`schema_version` (string), `totals` (`files_processed`, `valid_cues`, `overlap_warnings`, `rejected_cues`, `file_issues`), and `files`, one object per processed file with `source_file` and its four counts. Overlaps are counted inside valid cues, `no_cues` is counted in `file_issues`, and skipped inputs are shown in the UI only.

## Haystack / RAG ingestion example

Start with one cue per Haystack document so retrieval can point to an exact time range. This Python example is for downstream ingestion only; the exporter itself needs no install.

```python
import json
from pathlib import Path
from haystack import Document

with Path('cues.jsonl').open(encoding='utf-8') as stream:
    docs = []
    for line in stream:
        row = json.loads(line)
        docs.append(Document(content=row['text'], meta={
            key: value for key, value in row.items() if key != 'text'
        }))
```

If individual lines lack context, group neighboring cues within the same `source_file` (for example, up to 5 cues or 30 seconds, stopping at a long gap). Use the minimum `start_ms` and maximum `end_ms` across the chunk, keep each `(cue_id, cue_ordinal, start_ms, end_ms)` tuple as metadata, and include a batch ID if sources can share a filename. Skip or separately review overlaps for workflows that require non-overlapping quotes. Keep integer milliseconds for seek links; don't reconstruct them from rounded seconds.
