# Canonical Spine & Cross-Compatibility Analysis (Pre-Phase 3 & Phase 4 Gate)

- **Status:** Consolidated Architectural Note
- **Date:** 2026-12-18
- **Target Footprint:** `< 4 KB` zero-dependency Python 3 stdlib validator (`check_spine.py`)
- **License:** `MIT`

---

## 1. Summary

Before connecting workstation tools (Phase 3, such as optional notebook/RAG apps) or read-only accessible and creative views (Phase 4, such as spatial boards, SVG atlases, or `<= 680 Hz` audio surfaces), every record should pass through a single flat, append-only JSONL spine.

Building ad hoc, idiosyncratic art boards, lotus visualizers, or humming corkboards for personal pacing and expression is completely valid. The reason to standardize the JSONL interchange contract *before* Phase 3 and Phase 4 is practical: once multiple views and legacy tools read from the same corpus, agreeing on seven plain fields prevents date inversions, derived-note contamination, and repeated format adapters.

---

## 2. Unified Canonical Record Schema

Merging the explicit status states from earlier drafts with hash-pinned derivation links yields one line per record:

```json
{
  "record_id": "rec-0001",
  "register": "primary",
  "status": "VERIFIED",
  "forum": "US-CT",
  "raw_token": "4/11/24",
  "iso_date": "2024-04-11",
  "verbatim_span": "Voluntary surrender at Troop H.",
  "sha256": "<hex-sha256-of-verbatim_span-utf8>",
  "derived_from": []
}
```

### Field Rules

- **`register`:** One of `"primary"`, `"legal_scaffold"`, `"art"`, or `"node"`. Retrieval and LLM indexing filter strictly on `register == "primary"` so captions, poems, and summaries never feed back as source evidence.
- **`status`:** One of `"VERIFIED"`, `"CONFLICT_UNRESOLVED"`, or `"UNESTABLISHED"` so paywalled gaps and cross-filing disagreements stay visible rather than smoothed over.
- **`raw_token` + `forum` + `iso_date`:** Preserves what the source actually printed (`4/11/24` vs. `11/4/24`) right beside its jurisdiction tag and canonical `YYYY-MM-DD` date.
- **`derived_from`:** Empty (`[]`) for `"primary"` rows; non-empty list of `{"record_id": "...", "sha256": "..."}` back-pointers for every derived row.

This mirrors well-established patterns—event sourcing / CQRS (immutable write log feeding read-only views), W3C PROV-DM (`Entity` and `wasDerivedFrom`), and plain-text personal archives—without requiring any database server or external package.

---

## 3. Why Recommend a Single Python Stdlib Script (`check_spine.py`)

1. **Zero Disk & Dependency Overhead:** Runs directly on constrained ARM64 Termux (`< 4 KB`, Python 3 stdlib only: `hashlib`, `json`, `re`, `sys`, `pathlib`) as well as desktop Linux/macOS/Windows and GitHub Actions CI.
2. **Pre-Commit Enforcement Without Cloud Quota Burn:** Invoked from `.git/hooks/commit-msg`, it rejects broken back-pointers, hash mismatches, and unanchored ambiguous slash dates (`d1/d2/yy` with both values `<= 12`) in milliseconds before a commit enters Git history.
3. **One Gate Shared by Every Downstream View:** Whether a consumer is a CLI search script, a static SVG map builder, or a browser audio toy, it can assume validated UTF-8 JSONL rows.

### Known Limitations of `check_spine.py`

- **Structural Check Only, Not Truth Verification:** Matching `sha256` proves a string was not altered after ingestion; it cannot verify whether a human transcription matched a sealed paper exhibit or whether a date's `forum` tag was chosen accurately.
- **No Server-Side Execution on Mobile Web Edits:** Commits made directly through GitHub's mobile browser editor bypass local `.git/hooks/`, requiring either a follow-up local run or CI check.
- **Exact Byte Sensitivity:** Because `sha256` hashes exact UTF-8 bytes of `verbatim_span`, whitespace edits, smart-quote conversion, or light watermarking invalidate exact hash matches (matching the perturbation drop documented in `corpus-engine`). Normalize line endings once at ingest and keep `raw_token` untouched.
- **Regex Date Heuristics:** Detecting ambiguous `d1/d2/yy` patterns flags candidates for explicit `YYYY-MM-DD` pairing; it does not parse free-form prose dates in arbitrary languages.

---

## 4. Clean Integration With Legacy Systems & External Tools

Because flat line-delimited JSON (`UTF-8`) and `SHA-256` are supported across every mainstream environment, older and heterogeneous tools integrate through thin one-way adapters without touching the primary file:

| Legacy / External System | Integration Pattern (Read-Only From Spine) | Boundary Kept Intact |
| :--- | :--- | :--- |
| **SQLite / FTS5 / `BM25F` scripts** | Import only rows where `register == "primary"` into a disposable index table | Rebuilt anytime from JSONL; never treated as the source of truth |
| **Static SVG / HTML tools (`jurisdiction-law-atlas`, `sutra-abacus`, `zen-acoustic-thoughtboard`)** | Read validated JSONL or exported JSON snapshot to render map dots, lotus petals, or `<= 680 Hz` audio | Visual coordinates, hex palettes, and audio frequencies stay strictly in derived views |
| **Windows AutoHotkey (`.ahk`) / shell keybindings** | Query a tiny local CLI wrapper by `record_id` or keyword and copy `verbatim_span` + `iso_date` | Hotkeys never edit primary JSONL lines or paste unverified model prose into primary records |
| **W3C PROV-DM / CSV / Spreadsheet exports** | Map `record_id -> prov:Entity`, `derived_from -> prov:wasDerivedFrom`, and columns `iso_date,forum,raw_token,status` | Lossless tabular export for court chronologies or archival deposit |
| **Workstation RAG notebooks (Phase 3, e.g., `synapse` / Ollama)** | Mount primary JSONL read-only; run post-checks requiring `register == "primary"` and `\|E_out \ E_src\| == 0` | Generated notes and summaries write out as `register: "legal_scaffold"` or separate scratch files |

---

## 5. Idiosyncratic Craft vs. Pre-Phase 3/4 Interoperability

Building bespoke, personal, or idiosyncratic interfaces—a constellation board, a humming corkboard, a lotus wheel, or a custom color palette—is not an architectural mistake. Standard archival models preserve bytes and dates, whereas personal interfaces manage attention, sensory load, and creative exploration.

Establishing the shared JSONL contract *before* Phase 3 and Phase 4 simply avoids coupling those two jobs together:

- **Without a shared spine:** Every new notebook, hotkey script, or visualizer invents its own date format, ID scheme, and quote field, multiplying glue scripts and increasing the chance that a summary silently replaces a primary quote.
- **With a shared spine:** You can experiment freely with unconventional visuals and audio—or retire an interface completely—while keeping every primary record, `YYYY-MM-DD` date, `UNESTABLISHED` marker, and `SHA-256` link intact across old and new tools alike.
