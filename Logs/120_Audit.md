# Audit Log: Source Sheet 120

- **Date**: 2026-12-13
- **Target Sheet**: `111 Source Sheets/120.md` (`000 Source PDFs/120.pdf`)

## Stage 1: Vault & Source Sheet Fixes

### Flagged Sources Resolved (6)
1. **#2**: `רבינו - בחיי על דברים - פרק לא פסוק יד.md` $\to$ `רבנו בחיי - דברים - פרק לא פסוק יד.md`
   - Corrected author to `[[רבנו בחיי]]` and book to `דברים`. Cleared audit flag and `⚠️ (Needs Audit)` badge.
2. **#3**: `ספר תורת - המנחה לרבי יעקב סקילי - דרשה יט.md` $\to$ `רבי יעקב סקילי - תורת המנחה - דרשה יט.md`
   - Created `222 Authors/רבי יעקב סקילי.md`, set book to `תורת המנחה` and location to `דרשה יט`. Cleared audit flag and badge.
3. **#4**: `קרן - אורה על מסכת יבמות - דף נ עמוד א.md` $\to$ `רבי יצחק מקרלין - קרן אורה על מסכת יבמות - דף נ עמוד א.md`
   - Created `222 Authors/רבי יצחק מקרלין.md`, set book to `קרן אורה על מסכת יבמות`, preserved DH headline `### זכה משלימין לו`. Cleared audit flag and badge.
4. **#6**: `י - לבראשית - פרק ו פסוק ג רש.md` $\to$ `רש''י - בראשית - פרק ו פסוק ג.md`
   - Corrected author to `[[רש''י]]`, book to `בראשית`, location to `פרק ו פסוק ג`. Cleared audit flag and badge.
5. **#7**: `ם - לבראשית - פרק ו פסוק ג רשב.md` $\to$ `רשב''ם - בראשית - פסוק ג.md`
   - Corrected author to `[[רשב''ם]]`, book to `בראשית`, location to `פרק ו פסוק ג`. Cleared audit flag and badge.
6. **#20**: `ספר מגד - גבעות עולם - ד׳ ק-ק''א.md` $\to$ `רבי מיכל שורקין - מגד גבעות עולם - ד׳ ק-ק''א.md`
   - Created `222 Authors/רבי מיכל שורקין.md`, set book to `מגד גבעות עולם`. Cleared audit flag and badge.

### Additional Sources Fixed (3)
7. **#14**: `אליהו - תנא דבי אליהו אליהו רבה - פרשה טז.md` $\to$ `אליהו - תנא דבי אליהו רבה - פרשה טז.md`
   - Removed duplicate `אליהו` in book title.
8. **#21**: `רמב''ם - הנבוכים חלק שני - פרק מז.md` $\to$ `רמב''ם - מורה הנבוכים - חלק שני פרק מז.md`
   - Restored full book title `מורה הנבוכים` and moved `חלק שני פרק מז` to location, matching existing vault convention.
9. **#25**: `מדרש תנחומא - מקור - פרשת בראשית סימן יא.md` $\to$ `מדרש תנחומא - פרשת בראשית (ורשא) - סימן יא.md`
   - Replaced `מקור` fallback with `פרשת בראשית (ורשא)` and location `סימן יא`.

### Cleanup & Verification
- Removed 6 auto-generated bogus author notes from `222 Authors/`: `רבינו.md`, `ספר תורת.md`, `קרן.md`, `י.md`, `ם.md`, `ספר מגד.md`.
- Verified all 29 links, headlines, and image embeds in `111 Source Sheets/120.md` resolve with 0 broken links and 0 remaining audit flags.

## Stage 2: Root Cause Patches in `999 Scripts/process_source_sheets.py`
1. **`decode_line` (`\x1c` gershayim)**: Added `.replace('\x1c', '"')` alongside `\x1b` so Davka/Word PDF gershayim in `רש"י` and `רשב"ם` decode cleanly instead of splitting the acronym.
2. **Reversed parentheses in `m_eliyahu` & `m_tanchuma`**: Updated both regexes to accept visually reversed parentheses (`)ורשא(`, `)איש שלום(`) from RTL PDF streams, and normalized `m_eliyahu` book output to `תנא דבי אליהו רבה/זוטא`.
3. **`RESPONSA_SPECIAL_MAP` additions**: Added mappings and book/location handling for `רבינו בחיי`, `ספר תורת המנחה` / `תורת המנחה`, `קרן אורה`, `ספר מגד גבעות עולם` / `מגד גבעות עולם`, and `ספר מורה הנבוכים` / `מורה הנבוכים` (preventing `ספר מורה` from stripping `מורה` out of `מורה הנבוכים`).
