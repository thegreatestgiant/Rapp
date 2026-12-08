# Hasmonians Source Sheet Audit (`hasmonians.md`)

**Date**: 2026-12-08
**Sheet**: [[hasmonians]] (`000 Source PDFs/hasmonians.pdf`)
**Status**: Completed (12/12 sources verified, 0 broken links, 0 remaining audit flags)

---

## Stage 1: Vault & Sheet Fixes

### Flagged Sources Resolved (`⚠️ (Needs Audit)`)
1. **Source 7**: `רמב''ס - הלכות מגילה וחנוכה - פרק ג הלכה א`
   - **Issue**: Source PDF had typo `רמב"ס` instead of `רמב"ם`, generating bogus author `[[רמב''ס]]`.
   - **Fix**: Updated author to `[[רמב''ם]]`, renamed note to `רמב''ם - הלכות מגילה וחנוכה - פרק ג הלכה א.md`, cleared audit flags, updated master sheet embed, and deleted `222 Authors/רמב''ס.md`.
2. **Source 9**: `שו''ת מהריא''ץ - סי' ע''ח`
   - **Issue**: Book title `שו''ת מהריא''ץ` was used as author, and `חאו''ח` was omitted from location. Also, `hasmonians_p2_s4.png` included the header for Source 10 at the bottom.
   - **Fix**: Attributed to `[[הרב יהושע אהרן צבי וויינברגר]]`, book `שו''ת מהריא''ץ`, location `חאו''ח סי' ע''ח`. Renamed note to `הרב יהושע אהרן צבי וויינברגר - שו''ת מהריא''ץ - חאו''ח סי' ע''ח.md`, replaced `222 Authors/שו''ת מהריא''ץ.md` with `222 Authors/הרב יהושע אהרן צבי וויינברגר.md`, re-cropped `hasmonians_p2_s4.png` cleanly, and cleared audit flags.
3. **Source 10**: `טעם - זה אשר כפי שיבואר להלן...`
   - **Issue**: OCR merged `10) צניף מלוכה (הרב משה צבי נריה) עמוד 177` into the end of Source 9's block, causing the first body line (`טעם זה אשר...`) to be parsed as a header with bogus author `[[טעם]]`.
   - **Fix**: Corrected to `[[הרב משה צבי נריה]]`, book `צניף מלוכה`, location `עמוד 177`. Renamed note to `הרב משה צבי נריה - צניף מלוכה - עמוד 177.md`, created `222 Authors/הרב משה צבי נריה.md`, re-rendered `hasmonians_p2_s5.png` with the `10)` header included, cleared audit flags, and deleted `222 Authors/טעם.md`.

### Unflagged Sources Fixed
4. **Source 3**: `אברבנאל - בראשית - פרק פסוק ח-יב`
   - **Issue**: OCR misread `מט` as `LN`, which was stripped by ASCII cleanup.
   - **Fix**: Restored `פרק מט פסוק ח-יב` in metadata, headline, filename (`אברבנאל - בראשית - פרק מט פסוק ח-יב.md`), and master sheet embed.
5. **Source 5**: `ר''ן - דרשות הר''ן דרוש+`
   - **Issue**: OCR misread `ז` as `+`, and `דרוש` was left in `book` with empty `location`.
   - **Fix**: Updated to `ר''ן - דרשות הר''ן - דרוש ז.md` (Book: `דרשות הר''ן`, Location: `דרוש ז`) and updated master sheet embed.
6. **Source 12**: `תנ''ך - דברים אחדים להחיד''א-דרוש ל''ב`
   - **Issue**: `דברים` in `דברים אחדים` matched Tanach book `דברים`, misattributing the Chida's *Devarim Achadim* to `[[תנ''ך]]`.
   - **Fix**: Updated author to `[[חיד''א]]`, book `דברים אחדים`, location `דרוש ל''ב`, renamed to `חיד''א - דברים אחדים - דרוש ל''ב.md`, and updated master sheet embed.

---

## Stage 2: Root Cause Patches (`999 Scripts/process_source_sheets.py`)
1. Added `'רמב"ס'` / `"רמב''ס"` $\to$ `'רמב"ם'` to `AUTHOR_CANONICAL_MAP`.
2. Added `'שו"ת מהריא"ץ'` / `"שו''ת מהריא''ץ"` $\to$ `('הרב יהושע אהרן צבי וויינברגר', "שו''ת מהריא''ץ")` to `RESPONSA_SPECIAL_MAP`.
3. Added `'דברים אחדים להחיד"א'` / `"דברים אחדים להחיד''א"` / `'דברים אחדים'` $\to$ `('חיד"א', 'דברים אחדים')` to `RESPONSA_SPECIAL_MAP` (runs before `TANACH_BOOKS` matching).
4. Added `'צניף מלוכה'` $\to$ `('הרב משה צבי נריה', 'צניף מלוכה')` to `RESPONSA_SPECIAL_MAP`.
