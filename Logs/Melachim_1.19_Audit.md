# Melachim 1.19 Source Sheet Audit

## Summary
Audited `111 Source Sheets/melachim 1.19.md` (`000 Source PDFs/melachim 1.19.pdf`, Subject: *Navi*, Fall 2026 Final) — **13 sources across 2 pages** (scanned/image-only PDF). Because Tesseract OCR dropped or flipped parentheses on 4 numbered headers (`1מדרש`, `4ווהר`, `10(פסיקתא`, `13(אליהו`), the initial parser run only extracted 9 of 13 sources and misparsed several citations. Cropped all 13 sources cleanly from the PDF, created/standardized all 13 source notes in `333 Sources/`, created missing canonical author profiles (`מדרש שמואל`, `מדרש תנאים`), purged spurious fallback files (`222 Authors/ווהר.md`, `222 Authors/מדרש.md`, and malformed source notes), updated `111 Source Sheets/melachim 1.19.md`, and patched `999 Scripts/process_source_sheets.py`. Result: **13/13 sources verified, 0 audit flags, 0 broken embeds, 0 missing images, 0 missing author files.**

---

## 1. Issues Found & Resolved

### Missing Sources (4)
1. **Source #1 (`מדרש שמואל (בובר) פרשה כב`)**: Missed because OCR merged `1)` + `מדרש` into `1מדרש`. Cropped `melachim 1.19_p1_s1.png`, created `333 Sources/מדרש שמואל - בובר - פרשה כב.md` and `222 Authors/מדרש שמואל.md`.
2. **Source #4 (`זוהר כרך א (בראשית) פרשת לך לך דף צג עמוד א`)**: Missed because OCR merged `4)` + `זוהר` into `4ווהר`. Cropped `melachim 1.19_p1_s4.png`, created `333 Sources/זוהר - כרך א (בראשית) פרשת לך לך - דף צג עמוד א.md`.
3. **Source #10 (`פסיקתא רבתי (איש שלום) פרשה יא`)**: Missed because OCR flipped `10)` to `10(`. Cropped `melachim 1.19_p2_s2.png`, created `333 Sources/פסיקתא רבתי - פרשה יא.md`.
4. **Source #13 (`אליהו רבה (איש שלום) פרשה ה`)**: Missed because OCR flipped `13)` to `13(`. Cropped `melachim 1.19_p2_s5.png`, created `333 Sources/אליהו - רבה - פרשה ה.md`.

### Misparsed / Flagged Sources (7)
- **Source #2 (`זוהר כרך א (בראשית) פרשת ויגש דף רט עמוד א`)**: OCR misread `זוהר` as `ווהר`, creating flagged `ווהר - מקור - כרך א פרשת ויגש דף רט עמוד א.md` and `222 Authors/ווהר.md`. Standardized to `333 Sources/זוהר - כרך א (בראשית) פרשת ויגש - דף רט עמוד א.md` (`[[זוהר]]`, `melachim 1.19_p1_s2.png`) and purged spurious files.
- **Source #5 (`פרקי דרבי אליעזר (היגר) - "חורב" פרק כח`)**: Chapter `כח` was dropped (`פרקי דרבי אליעזר - חורב - פרק.md`). Standardized to `333 Sources/פרקי דרבי אליעזר - חורב - פרק כח.md` (`melachim 1.19_p1_s5.png`).
- **Source #6 (`ספר בני יששכר - מאמרי חדש תשרי - מאמר ד`)**: `חדש` was dropped (`מאמרי תשרי-מאמר ד`). Standardized to `333 Sources/רבי צבי אלימלך מדינוב - בני יששכר - מאמרי חדש תשרי - מאמר ד.md` (`melachim 1.19_p1_s6.png`).
- **Source #7 (`אליהו זוטא (איש שלום) פרשה ח`)**: Book fell back to `מקור`. Standardized to `333 Sources/אליהו - זוטא - פרשה ח.md` (`[[אליהו]]`, `melachim 1.19_p1_s7.png`).
- **Source #8 (`מכילתא דרבי ישמעאל בא - מס' דפסחא בא פרשה א ד"ה בארץ מצרים`)**: Split on ` - ` mangled `בא - מס'` into `בא-מ - ס'`. Standardized to `333 Sources/מכילתא - דרבי ישמעאל - בא - מס' דפסחא בא פרשה א ד''ה בארץ מצרים.md` (`melachim 1.19_p1_s8.png`).
- **Source #9 (`מדרש תנחומא (ורשא) פרשת פקודי סימן ג`)**: `(ורשא)` recension was not matched, causing fallback to `מקור`. Standardized to `333 Sources/מדרש תנחומא - פרשת פקודי (ורשא) - סימן ג.md` (`melachim 1.19_p2_s1.png`).
- **Source #12 (`מדרש תנאים לדברים פרק ה פסוק יד`)**: OCR misread `תנאים`, causing fallback to `[[מדרש]]` and body text leaking into the location. Created `222 Authors/מדרש תנאים.md`, standardized to `333 Sources/מדרש תנאים - לדברים - פרק ה פסוק יד.md` (`melachim 1.19_p2_s4.png`), and purged `222 Authors/מדרש.md` and the malformed note.

### Image Re-indexing (2)
- **Source #3 (`רבי יהודה דוד אייזנשטיין - אוצר המדרשים - עמוד קצד ד''ה כל ימי בראשית`)**: Updated image embed from `p1_s2.png` to `melachim 1.19_p1_s3.png`.
- **Source #11 (`רדב''ז - שו''ת רדב''ז חלק ו - סימן ב אלפים רצד`)**: Updated image embed from `p2_s2.png` to `melachim 1.19_p2_s3.png`.

---

## 2. Stage 2 — Parser Root Cause Fixes (`999 Scripts/process_source_sheets.py`)

1. **OCR Numbered Header Tolerance**: When `is_ocr` is True, updated header regex to allow flipped `(` or dropped `)` directly before Hebrew text (`^\(?\s*(\d{1,2})\s*(?:[\)\(\.\-]|:(?!\d)|(?=[\u0590-\u05FF]))`).
2. **Canonical Author Map Additions**: Added `'ווהר': 'זוהר'`, `'מדרש שמואל': 'מדרש שמואל'`, and `'מדרש תנאים': 'מדרש תנאים'` to `AUTHOR_CANONICAL_MAP`.
3. **Structured Citation Rules in `parse_citation`**:
   - Extended `אליהו` rule to handle both `אליהו רבה` and `אליהו זוטא`.
   - Generalized `מדרש תנחומא` recension group from `(בובר)` to `([^)]+)` (handling `(ורשא)`, etc.).
   - Added dedicated rules for `מדרש שמואל`, `מדרש תנאים`, `פסיקתא רבתי`, `פרקי דרבי אליעזר`, and `זוהר`/`ווהר`.
