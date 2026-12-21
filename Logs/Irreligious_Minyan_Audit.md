# Audit Log: irreligious minyan

**Date**: 2026-12-21
**Sheet**: [[irreligious minyan]] (`111 Source Sheets/irreligious minyan.md`)
**PDF**: `000 Source PDFs/irreligious minyan.pdf`

## Summary of Fixes
1. **Source #7 (`שו"ת מלמד להועיל חלק א (או"ח) סימן כט`)**:
   - Resolved fallback author `[[שו''ת מלמד]]` to canonical `[[רבי דוד צבי הופמן]]`.
   - Created `222 Authors/רבי דוד צבי הופמן.md` and `333 Sources/רבי דוד צבי הופמן - שו''ת מלמד להועיל - חלק א או''ח סימן כט.md` (preserving `### שאלה` DH heading).
   - Updated embed in `111 Source Sheets/irreligious minyan.md` and removed `⚠️ (Needs Audit)` badge.
   - Deleted obsolete `333 Sources/שו''ת מלמד - להועיל חלק א - סימן כט.md` and `222 Authors/שו''ת מלמד.md` (no other sheets linked to them).

## Script Patches (`999 Scripts/process_source_sheets.py`)
- Added `'מלמד להועיל'`, `'שו"ת מלמד להועיל'`, and `"שו''ת מלמד להועיל"` $\to$ `'רבי דוד צבי הופמן'` to `AUTHOR_CANONICAL_MAP`.
- Added `'מלמד להועיל'`, `'שו"ת מלמד להועיל'`, and `"שו''ת מלמד להועיל"` $\to$ `('רבי דוד צבי הופמן', 'שו"ת מלמד להועיל')` to `RESPONSA_SPECIAL_MAP`.
- Verified `py_compile` and `parse_citation('שו"ת מלמד להועיל חלק א (או"ח) סימן כט')` $\to$ `('רבי דוד צבי הופמן', 'שו"ת מלמד להועיל', 'חלק א סימן כט', False, None)`.

## Verification (9/9)
| # | Source Note | Author | Status | Image Crop(s) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `תלמוד בבלי - מסכת סנהדרין - דף ב עמוד א` | `[[תלמוד בבלי]]` | ✅ Verified | `irreligious minyan_p1_s1.png` |
| 2 | `תלמוד בבלי - מסכת מגילה - דף כג עמוד ב` | `[[תלמוד בבלי]]` | ✅ Verified | `irreligious minyan_p1_s2.png` |
| 3 | `אגרות משה - חלק או''ח א - סימן כג` | `[[אגרות משה]]` | ✅ Verified | `irreligious minyan_p1_s3.png` |
| 4 | `אגרות משה - חלק או''ח ג - סימן יד` | `[[אגרות משה]]` | ✅ Verified | `irreligious minyan_p1_s4.png` |
| 5 | `תלמוד ירושלמי - מסכת מגילה - פרק ד דף עה טור ב -ה''ד` | `[[תלמוד ירושלמי]]` | ✅ Verified | `irreligious minyan_p1_s5.png`, `irreligious minyan_p2_cont.png` |
| 6 | `רבנו בחיי - ויקרא - פרק כב פסוק לב` | `[[רבנו בחיי]]` | ✅ Verified | `irreligious minyan_p2_s1.png` |
| 7 | `רבי דוד צבי הופמן - שו''ת מלמד להועיל - חלק א או''ח סימן כט` | `[[רבי דוד צבי הופמן]]` | 🔧 Fixed | `irreligious minyan_p2_s2.png` |
| 8 | `שולחן ערוך - אורח חיים - סימן נה סעיף יא` | `[[שולחן ערוך]]` | ✅ Verified | `irreligious minyan_p2_s3.png` |
| 9 | `משנה ברורה - סימן נה סעיף יא` | `[[משנה ברורה]]` | ✅ Verified | `irreligious minyan_p2_s4.png` |
