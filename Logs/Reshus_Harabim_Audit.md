# Reshus Harabim Source Sheet Audit

**Date**: 2026-12-02  
**Target Sheet**: `111 Source Sheets/reshus harabim.md`  
**Source PDF**: `000 Source PDFs/reshus harabim.pdf`  

---

## Stage 1: Vault & Sheet Fixes

All 13 sources on `111 Source Sheets/reshus harabim.md` were audited against their cropped images in `444 Attachments/` and the `Gemini.md` Source File Conventions.

### 1. Flagged Source Resolved (`## 9 ⚠️`)
- **Original File**: `333 Sources/נועם - מקור - ח''ו ד׳ ל''ה.md`
- **Issue**: `audit_needed: true` (`"Author fell back to token 'נועם'"`). The cropped image (`reshus harabim_p1_s9.png`) is a responsum/letter signed by **Rabbi Shlomo David Kahana** (`שלמה דוד כהנא`), published in the Torah periodical **נועם** (*Noam*, Vol. 6 / `ח''ו`, p. 35 / `ד׳ ל''ה`).
- **Fixes Applied**:
  - Created canonical author note `222 Authors/רבי שלמה דוד כהנא.md` with aliases and background info.
  - Deleted spurious fallback author note `222 Authors/נועם.md`.
  - Renamed source file to `333 Sources/רבי שלמה דוד כהנא - נועם - ח''ו ד׳ ל''ה.md`.
  - Updated YAML frontmatter (`author: "[[רבי שלמה דוד כהנא]]"`, `book: "נועם"`, `location: "ח''ו ד׳ ל''ה"`), DataView fields, and main headline (`### רבי שלמה דוד כהנא - נועם - ח''ו ד׳ ל''ה`).
  - Removed `needs-audit` tag, `audit_needed`, `audit_reason`, and the `> [!warning] Audit Flag` callout.
  - Removed `⚠️ (Needs Audit)` badge on `111 Source Sheets/reshus harabim.md` and updated the embed link.

### 2. Truncated Location Fixed (`## 1`)
- **Original File**: `333 Sources/תלמוד בבלי - מסכת שבת - דף ד עמוד ב ''הי רבי'' עד דף ה עמוד א ''לפי שאינו דומה לדגלי.md`
- **Issue**: Location was truncated at 60 characters, dropping ` מדבר''` from `"לפי שאינו דומה לדגלי מדבר"` (as shown in `reshus harabim_p1_s1.png`).
- **Fixes Applied**:
  - Updated `location`, `Location::`, and main headline to end with `מדבר''`.
  - Renamed file to `333 Sources/תלמוד בבלי - מסכת שבת - דף ד עמוד ב ''הי רבי'' עד דף ה עמוד א ''לפי שאינו דומה לדגלי מדבר''.md`.
  - Updated embed link in `111 Source Sheets/reshus harabim.md`.

### 3. Headline Convention Standardized (`## 4`, `## 5`, `## 11`)
- **Source 4** (`333 Sources/רש''י - מסכת עירובין - דף ו עמוד א ד''ה רשות הרבים.md`): Updated main headline from `### רשות הרבים` to `### רש''י - מסכת עירובין - דף ו עמוד א ד''ה רשות הרבים` and updated the sheet embed.
- **Source 5** (`333 Sources/תוספות - מסכת עירובין - דף ו עמוד א ד''ה כיצד מערבין.md`): Updated main headline from `### כיצד מערבין דרך רה"ר` to `### תוספות - מסכת עירובין - דף ו עמוד א ד''ה כיצד מערבין` and updated the sheet embed.
- **Source 11** (`333 Sources/ערוך השולחן - אורח חיים - סימן שמה סעיף כ - כב.md`): Updated main headline from `### סעיף כ` to `### ערוך השולחן - אורח חיים - סימן שמה סעיף כ - כב` and updated the sheet embed.

### 4. Verified Clean Sources
- Sources **2, 3, 6, 7, 8, 10** (including both `reshus harabim_p1_s10.png` and `reshus harabim_p2_cont.png`)**, 12, 13** were verified clean with accurate metadata, author links, headlines, and image embeds.

---

## Stage 2: Root Cause Patches (`999 Scripts/process_source_sheets.py`)

1. **Kovetz Noam Vol. 6 p. 35 Citation Mapping (`parse_citation`)**:
   - Added explicit recognition for `^נועם\s+ח["״'׳]?ו\s+ד['׳]?\s*ל["״'׳]?ה` returning `("רבי שלמה דוד כהנא", "נועם", "ח''ו ד׳ ל''ה", False, None)`.
2. **Prevent Location/Filename Truncation (`create_or_update_source`)**:
   - Increased component truncation limits from `[:60]` to `[:80]` (author/book) and `[:120]` (location), and increased `file_base` cap from `100` to `150` characters so long Gemara range citations are not cut off mid-quote.

---

## Verification
- Compiled `999 Scripts/process_source_sheets.py` and verified `parse_citation('נועם ח"ו ד\' ל"ה')` returns `('רבי שלמה דוד כהנא', 'נועם', "ח''ו ד׳ ל''ה", False, None)`.
- Verified all 13 embeds in `111 Source Sheets/reshus harabim.md` resolve to existing files, exact headlines, and existing `.png` attachments.
