# Cue Timestamp Export — Subtitle QC Fixtures & Schema Reference

Reliable `.srt` and WebVTT (`.vtt`) normalization for **Haystack / RAG video knowledge bases**, timestamp provenance, and subtitle QA.

When teams strip HTML/VTT markup out of transcripts for vector search or LLM chunking, naive regex scripts silently mangle timestamps, drop cue IDs, or overlook overlapping/negative-duration cues.

## Free Browser Single-File Subtitle QC Checker
Inspect one `.srt` or `.vtt` file locally in your browser (BOM/CRLF normalization, broken timing & overlap detection, CSV/JSONL row preview, and clean `.txt` download):
- **Free online QC tool:** https://cue-timestamp-export.pages.dev/?utm_source=github&utm_medium=readme

Need multi-file batch export of `cues.csv`, Haystack-ready `cues.jsonl`, `rejects.csv`, and `qc-summary.json` in a standalone zero-install offline HTML app (`file://`)? See the **Offline Batch Kit ($19)** linked on the tool page.

## Why This Matters for RAG & Haystack
- Keeps exact integer `start_ms` and `end_ms` alongside original `start_timestamp` and `end_timestamp` tokens—never rounds or invents missing timings.
- Preserves original `cue_id` (falling back deterministically to 1-based `cue_ordinal`).
- Flags source-order overlaps (`qc_flags: ["overlap"]`) and isolates rejected blocks into `rejects.csv` (`malformed_timing`, `invalid_duration`, `empty_text`, `no_cues`).

See [`SCHEMA.md`](SCHEMA.md) for the complete `cues.csv`, `cues.jsonl`, `rejects.csv`, `qc-summary.json` contract and Python Haystack ingestion example, plus `fixtures/messy.srt` and `fixtures/messy.vtt` for realistic test edge cases.

## License
Synthetic subtitle fixtures and schema documentation in this public repository are released under the [MIT License](LICENSE).
