---
name: audit-source-sheet
description: >-
  Audit, verify, and fix an Obsidian Halacha/Gemara source sheet in
  111 Source Sheets/ against its PDF in 000 Source PDFs/, resolve flagged
  fallback authors and corrupted titles, partition multi-sheet headings,
  verify all embeds and image crops, patch 999 Scripts/process_source_sheets.py
  for root causes, and log the audit.
---

# Source Sheet Audit Workflow

Follow this strict order of operations: **review past logs, fix the sheet and vault files first, and then patch the parser script**.

## Stage 0: Review Context & Past Logs

1. **Check Previous Audit Logs**:
   - Scan `Logs/*_Audit.md` for prior canonical author choices, multi-sheet conventions, and root-cause patches already applied to `999 Scripts/process_source_sheets.py`.
2. **Extract PDF Headers**:
   - Use `.venv/bin/python` with PyMuPDF (`fitz`) and `decode_text()` from `999 Scripts/process_source_sheets.py` to extract all numbered headers `(1`, `(2`, ... from `000 Source PDFs/<sheet>.pdf` by `y`-coordinate.

## Stage 1: Fix the Sheet and Vault Sources

1. **Triage Flagged & Anomalous Sources First**:
   - Scan `111 Source Sheets/<sheet>.md` and linked `333 Sources/` notes for:
     - `⚠️ (Needs Audit)` badges
     - `audit_needed: true` / `#needs-audit` frontmatter
     - `> [!warning] Audit Flag: Needs Verification` callouts
   - Inspect the cropped image(s) in `444 Attachments/` to confirm the exact citation and Dibur Hamatchil.
2. **Verify & Fix Each Source (Parallelize via `invoke_subagent` for large sheets)**:
   - **Canonical Author**: Cross-reference `222 Authors/` and verify via web search if needed. Use the author's name (e.g., `רבי דוד אורטנברג`, `רבי ישראל איסרלן`), except for universally known sefarim (`חזון איש`, `חתם סופר`, `שולחן ערוך`, `משנה ברורה`, `מגן אברהם`, `כף החיים`).
   - **Naming & Headlines**: Rename/create source notes as `[Author] - [Book] - [Location].md`. Preserve any existing user study notes and Dibur Hamatchil (`### [DH]`) headings; otherwise match the headline to the filename.
   - **2-Header Layout**: Keep `### Source Image` (with `![[...png]]` crops) at the top, followed by `### [Title or DH]`. Master sheets must embed only the title/DH heading (`![[File#Heading]]`).
   - **Multi-Source / Multi-Sheet Heading Partitioning**:
     - If a source note in `333 Sources/` is referenced by **multiple sheets** in `111 Source Sheets/`, partition its study notes under distinct `### <sheet name>` (or `### <DH>`) headings and update each sheet's embed (`![[File#<heading>]]`) without overwriting existing notes.
     - If **multiple sources on the same sheet** share an identical header (e.g., two sections of one responsum), disambiguate them into separate notes (`אות א`, `אות ב`) or distinct `### <DH>` headings rather than collapsing crops together.
   - **Cleanup**: Delete spurious fallback author notes in `222 Authors/` and old corrupted source notes in `333 Sources/` only after verifying no other sheets link to them.
3. **Full Sheet Verification**:
   - Confirm 0 `Needs Audit` flags, all `![[File#Heading]]` embeds resolve, every `### Heading` exists, every `author` frontmatter links to an existing `222 Authors/` note, and every image crop (including `_cont.png` multi-page continuations) exists in `444 Attachments/`.

## Stage 2: Root-Cause Script Patch & Logging

1. **Patch `999 Scripts/process_source_sheets.py`**:
   - Trace fallback-author or title-splitting bugs to `KNOWN_AUTHORS`, `AUTHOR_CANONICAL_MAP`, `RESPONSA_SPECIAL_MAP`, or header regexes.
   - Patch the script and verify with `parse_citation()` that the problematic PDF headers parse cleanly with `audit_needed=False`.
   - **Mandatory Regression Test**: Any time you edit `999 Scripts/process_source_sheets.py`, test it before finishing (e.g., `.venv/bin/python -m py_compile process_source_sheets.py` and run `process_source_sheets.py` on the audited PDF or `--help` + `parse_citation()` checks) to ensure no syntax or runtime regressions were introduced.
2. **Log the Audit**:
   - Write `Logs/<Topic>_Audit.md` summarizing flagged fixes, multi-sheet/disambiguation updates, script patches, and a full `N/N` verification table.
3. **Git Policy**:
   - Do **not** commit automatically. Only commit when the user explicitly asks, using the `🤨` prefix (e.g., `🤨 <Subject> - <Topic>`) and excluding `999 Scripts/__pycache__/`.
