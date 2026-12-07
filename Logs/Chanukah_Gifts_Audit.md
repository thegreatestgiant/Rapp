# Chanukah Gifts Source Sheet Audit

## Summary
Audited `111 Source Sheets/chanukah gifts.md` (`000 Source PDFs/chanukah gifts.pdf`, Subject: *Halacha*, Fall 2026 Final) — 13 embedded sources across 2 pages. Verified every citation against the decoded Davka font text stream and English PDF text, resolved all 8 flagged sources (`⚠️ (Needs Audit)`) plus 1 malformed Shulchan Aruch citation (#6), created 7 canonical author notes in `222 Authors/`, purged 8 corrupt fallback author files and 9 malformed legacy source files, and patched all parser root causes in `999 Scripts/process_source_sheets.py`. Result: **0 audit flags, 0 broken embeds, 0 missing images, 0 missing author files, 100% clean notes.**

---

## 1. Flagged & Anomalous Sources Resolved

1. **Source #5 (`גבורות יצחק חנוכה ס׳ ל"ד`)**:
   - **Issue**: Unmapped sefer *Gevuros Yitzchak* fell back to `author: "[[גבורות]]"`, `book: "יצחק חנוכה"`.
   - **Resolution**: Attributed to **הרב אברהם יצחק סורוצקין** (Rosh Yeshiva of Telshe). Standardized to `333 Sources/הרב אברהם יצחק סורוצקין - גבורות יצחק - חנוכה ס׳ ל''ד.md`; created `222 Authors/הרב אברהם יצחק סורוצקין.md`; purged `222 Authors/גבורות.md`.

2. **Source #6 (`סעיף ב` / `שולחן ערוך אורח חיים הלכות חנוכה סימן תרע`)**:
   - **Issue**: Because `סעיף ב` appeared on the line above `שולחן ערוך אורח חיים הלכות חנוכה סימן תרע`, `loc_match` matched `סעיף` at index 0, setting `book: "מקור"` and `location: "סעיף ב שולחן ערוך אורח חיים הלכות חנוכה סימן תרע"`.
   - **Resolution**: Standardized to `333 Sources/שולחן ערוך - אורח חיים - סימן תרע סעיף ב.md` (`author: "[[שולחן ערוך]]"`, `book: "אורח חיים"`, `location: "סימן תרע סעיף ב"`).

3. **Source #7 (`אבני ישפה או"ח א - קכט`)**:
   - **Issue**: Unmapped responsa *Avnei Yashfei* fell back to `author: "[[אבני]]"`, `book: "ישפה או''ח א - קכט"`.
   - **Resolution**: Attributed to **הרב ישראל פסח פיינהנדלר**. Standardized to `333 Sources/הרב ישראל פסח פיינהנדלר - אבני ישפה - או''ח א סימן קכט.md`; created `222 Authors/הרב ישראל פסח פיינהנדלר.md`; purged `222 Authors/אבני.md`.

4. **Source #8 (`ארחות רבנו חלק ג׳ (עמודים א-ב)`)**:
   - **Issue**: Unmapped work *Orchos Rabbeinu* fell back to `author: "[[ארחות]]"`, `book: "רבנו חלק ג׳"`.
   - **Resolution**: Attributed to **הרב אברהם הלוי הורוויץ**. Standardized to `333 Sources/הרב אברהם הלוי הורוויץ - ארחות רבנו - חלק ג׳ עמודים א-ב.md`; created `222 Authors/הרב אברהם הלוי הורוויץ.md`; purged `222 Authors/ארחות.md`.

5. **Source #9 (`חיים שיש בהם' מועדי השנה עמ׳ רמח`)**:
   - **Issue**: Unmapped work *Chaim Sheyesh Bahem* fell back to `author: "[[חיים]]"`, `book: "שיש בהם' מועדי השנה"`.
   - **Resolution**: Attributed to **הרב יצחק שרגא גראס**. Standardized to `333 Sources/הרב יצחק שרגא גראס - חיים שיש בהם מועדי השנה - עמ׳ רמח.md`; created `222 Authors/הרב יצחק שרגא גראס.md`; purged `222 Authors/חיים.md`.

6. **Source #10 (`אמת ליעקב או"ח ס׳ תרע`)**:
   - **Issue**: Unmapped *Emes L'Yaakov* fell back to `author: "[[אמת]]"`, `book: "ליעקב או''ח"`, and extracted `שאלה` as a DH anchor.
   - **Resolution**: Attributed to existing canonical author **`[[רבי יעקב קמנצקי]]`**. Standardized to `333 Sources/רבי יעקב קמנצקי - אמת ליעקב - אורח חיים סימן תרע.md`; purged `222 Authors/אמת.md`.

7. **Source #11 (`שפתי חיים על מועדים חלק ב׳ (עמוד קלד)`)**:
   - **Issue**: Unmapped *Sifsei Chaim* fell back to `author: "[[שפתי]]"`, `book: "חיים על מועדים חלק ב׳"`.
   - **Resolution**: Attributed to **הרב חיים פרידלנדר**. Standardized to `333 Sources/הרב חיים פרידלנדר - שפתי חיים על מועדים - חלק ב׳ עמוד קלד.md`; created `222 Authors/הרב חיים פרידלנדר.md`; purged `222 Authors/שפתי.md`.

8. **Source #12 (`בינת ישראל - שפירא' ישראל בן חיים מאיר יחיאל (קאזניץ) ס"ג ע"א`)**:
   - **Issue**: Unmapped *Binas Yisrael* fell back to `author: "[[בינת]]"`.
   - **Resolution**: Attributed to **רבי ישראל שפירא מגרודז'יסק**. Standardized to `333 Sources/רבי ישראל שפירא מגרודז'יסק - בינת ישראל - ס''ג ע''א.md`; created `222 Authors/רבי ישראל שפירא מגרודז'יסק.md`; purged `222 Authors/בינת.md`.

9. **Source #13 (`The Original "CHANUKAH GELT" by Marvin Tameanko, The Shekel, vol. 33, no. 6, 2000, pp. 17-8`)**:
   - **Issue**: English `m_by` regex failed to stop at `,` after the author's name, leaving the entire title + `by Marvin Tameanko` as the `author`.
   - **Resolution**: Standardized to `333 Sources/Marvin Tameanko - The Original ''CHANUKAH GELT'' (The Shekel, vol. 33, no. 6, 2000) - pp. 17-8.md`; created `222 Authors/Marvin Tameanko.md`; purged `222 Authors/The Original ''CHANUKAH GELT'' by Marvin Tameanko.md`.

---

## 2. Complete Sheet Verification (13/13)

| # | Canonical Title | Canonical Author | Status |
|---|---|---|---|
| 1 | `תלמוד בבלי - מסכת שבת - דף כא עמוד ב` | [[תלמוד בבלי]] | ✅ Verified |
| 2 | `רש''י - מסכת שבת - דף כא עמוד ב` | [[רש''י]] | ✅ Verified |
| 3 | `רמב''ם - הלכות מגילה וחנוכה - פרק ג הלכה ג` | [[רמב''ם]] | ✅ Verified |
| 4 | `רמב''ם - הלכות יום טוב - פרק ו הלכה יז` | [[רמב''ם]] | ✅ Verified |
| 5 | `הרב אברהם יצחק סורוצקין - גבורות יצחק - חנוכה ס׳ ל''ד` | [[הרב אברהם יצחק סורוצקין]] | 🔧 **Fixed** |
| 6 | `שולחן ערוך - אורח חיים - סימן תרע סעיף ב` | [[שולחן ערוך]] | 🔧 **Fixed** |
| 7 | `הרב ישראל פסח פיינהנדלר - אבני ישפה - או''ח א סימן קכט` | [[הרב ישראל פסח פיינהנדלר]] | 🔧 **Fixed** |
| 8 | `הרב אברהם הלוי הורוויץ - ארחות רבנו - חלק ג׳ עמודים א-ב` | [[הרב אברהם הלוי הורוויץ]] | 🔧 **Fixed** |
| 9 | `הרב יצחק שרגא גראס - חיים שיש בהם מועדי השנה - עמ׳ רמח` | [[הרב יצחק שרגא גראס]] | 🔧 **Fixed** |
| 10 | `רבי יעקב קמנצקי - אמת ליעקב - אורח חיים סימן תרע` | [[רבי יעקב קמנצקי]] | 🔧 **Fixed** |
| 11 | `הרב חיים פרידלנדר - שפתי חיים על מועדים - חלק ב׳ עמוד קלד` | [[הרב חיים פרידלנדר]] | 🔧 **Fixed** |
| 12 | `רבי ישראל שפירא מגרודז'יסק - בינת ישראל - ס''ג ע''א` | [[רבי ישראל שפירא מגרודז'יסק]] | 🔧 **Fixed** |
| 13 | `Marvin Tameanko - The Original ''CHANUKAH GELT'' (The Shekel, vol. 33, no. 6, 2000) - pp. 17-8` | [[Marvin Tameanko]] | 🔧 **Fixed** |

---

## 3. Stage 2 — Parser Root Cause Fixes (`999 Scripts/process_source_sheets.py`)

1. **Added Sefarim & Authors**: Added `גבורות יצחק` (הרב אברהם יצחק סורוצקין), `אבני ישפה` (הרב ישראל פסח פיינהנדלר), `ארחות רבנו` (הרב אברהם הלוי הורוויץ), `חיים שיש בהם` (הרב יצחק שרגא גראס), `אמת ליעקב` (רבי יעקב קמנצקי), `שפתי חיים` (הרב חיים פרידלנדר), `בינת ישראל` (רבי ישראל שפירא מגרודז'יסק), and `Marvin Tameanko` to `KNOWN_AUTHORS`, `AUTHOR_CANONICAL_MAP`, and `RESPONSA_SPECIAL_MAP`.
2. **Shulchan Aruch Inverted `סעיף` Header Fix**: Added a handler when `author == "שולחן ערוך"` and `book` fell back to `"מקור"` (because `סעיף` preceded `שולחן ערוך ... סימן ...`), extracting the Chelek (`אורח חיים`, `יורה דעה`, `אבן העזר`, `חושן משפט`) and normalizing location to `סימן X סעיף Y`.
3. **English `<Title> by <Author>, <Pub>, pp. X` Parsing**: Updated `m_by` regex to terminate the author group at `,` as well as `.` and whitespace-prefixed date/page markers, and split `pp.`/`vol.` location suffixes cleanly.
4. **Siman Abbreviation (`ס"[א-ת]`) & Leading Apostrophe Cleanup**: Added `ס"[א-ת]` / `ס''[א-ת]` to `RESPONSA_SPECIAL_MAP` location matching (fixing `בינת ישראל` `ס"ג ע"א`) and stripped leading stray apostrophes from `extra_book`.
