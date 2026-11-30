# Tefillin Chol Hamoed Source Sheet Audit

## Summary
Audited `111 Source Sheets/tefillin chol hamoed.md` (`000 Source PDFs/tefillin chol hamoed.pdf`, Subject: *Halacha*, Fall 2026 Final) — 20 embedded sources across 4 pages.
1. **Resolved Flagged Fallback Authors & Corrupted Titles**:
   - **Source #9 & #17 (`תרומת הדשן חלק ב סימן קח` & `סימן קז`)**:
     - *Issue*: Unrecognized responsa title caused author fallback to token `תרומת`, creating corrupted notes `תרומת - הדשן חלק ב - סימן קח.md` and `תרומת - הדשן חלק ב - סימן קז.md` and spurious author note `222 Authors/תרומת.md`.
     - *Resolution*: Corrected attribution to canonical author **`[[רבי ישראל איסרלן]]`** (Baal Terumat HaDeshen). Created canonical author file `222 Authors/רבי ישראל איסרלן.md`. Renamed notes to **`רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קח.md`** and **`רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קז.md`**, and purged spurious `222 Authors/תרומת.md`.
   - **Source #20 (`מפניני הרב דף כ"ג`)**:
     - *Issue*: Unrecognized sefer title caused author fallback to token `מפניני`, creating corrupted note `מפניני - הרב - ד׳ כ''ג.md` and spurious author note `222 Authors/מפניני.md`.
     - *Resolution*: Attributed to canonical author **`[[הרב צבי שכטר]]`** (Rav Hershel Schachter). Renamed note to **`הרב צבי שכטר - מפניני הרב - דף כ''ג.md`**, linked to existing `222 Authors/הרב צבי שכטר.md`, and purged spurious `222 Authors/מפניני.md`.
   - **Source #10 (`הלכות קטנות לרא"ש (מנחות) הלכות תפילין סימן טז`)**:
     - *Issue*: Greedy keyword matching on `הלכות קטנות` misattributed the source to Rabbi Yaakov Chagiz (author of Responsa *Halakhot Ketannot*), leaving `לרא''ש הלכות תפילין` as the book.
     - *Resolution*: Re-attributed to canonical author **`[[רא''ש]]`** (Rabbeinu Asher). Renamed note to **`רא''ש - הלכות קטנות הלכות תפילין - סימן טז.md`**, linked to existing `222 Authors/רא''ש.md`.
2. **Embed and Link Verification**:
   - Updated `111 Source Sheets/tefillin chol hamoed.md` with all corrected embed targets and removed all `⚠️ (Needs Audit)` badges.
   - Verified that all 20 sources have corresponding `.md` notes, correct headlines, and valid image crop embeds across `444 Attachments/`.
3. **Multi-Page Continuation Integrity**:
   - Source #8 (`רשב"א`): Verified multi-page continuation crop `tefillin chol hamoed_p2_cont.png` properly embedded in `333 Sources/רשב''א - שו''ת הרשב''א המיוחסות לרמב''ן - סימן רלז.md`.
   - Source #16 (`משנה ברורה`): Verified multi-page continuation crop `tefillin chol hamoed_p4_cont.png` properly embedded in `333 Sources/משנה ברורה - סימן לא סעיף ב.md`.
4. **Script Root-Cause Patches (`999 Scripts/process_source_sheets.py`)**:
   - Added `תרומת הדשן`, `ספר תרומת הדשן`, `מפניני הרב`, and `ספר מפניני הרב` to `RESPONSA_SPECIAL_MAP`, `AUTHOR_CANONICAL_MAP`, and `KNOWN_AUTHORS`.
   - Added chelek extraction support for `תרומת הדשן` in `RESPONSA_SPECIAL_MAP` (`חלק ב` extraction).
   - Added `הלכות קטנות לרא"ש` and `הלכות קטנות הרא"ש` to `RESPONSA_SPECIAL_MAP` mapped to `("רא''ש", 'הלכות קטנות')` to prevent false positive attribution to Rabbi Yaakov Chagiz.
5. **Result**: **20/20 sources fully verified, 0 audit flags, 0 broken embeds, 0 missing images, 0 spurious author notes.**

---

## 1. Flagged & Anomalous Sources Resolved

### 1. Source #9 & #17 (`תרומת הדשן חלק ב`)
- **Header in PDF**: `(9 תרומת הדשן חלק ב (פסקים וכתבים) סימן קח`, `(17 תרומת הדשן חלק ב (פסקים וכתבים) סימן קז`
- **Issue**: Unmapped responsa sefer caused fallback tokenization to author `תרומת` and book `הדשן חלק ב`.
- **Resolution**:
  - Attributed to canonical author **`[[רבי ישראל איסרלן]]`**.
  - Created author file **`222 Authors/רבי ישראל איסרלן.md`**.
  - Standardized source notes to **`333 Sources/רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קח.md`** and **`333 Sources/רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קז.md`**.
  - Purged spurious fallback author **`222 Authors/תרומת.md`**.

### 2. Source #10 (`הלכות קטנות לרא"ש הלכות תפילין`)
- **Header in PDF**: `(10 הלכות קטנות לרא"ש (מנחות) הלכות תפילין סימן טז`
- **Issue**: `הלכות קטנות` matched Rabbi Yaakov Chagiz in author map before checking the Rosh context.
- **Resolution**:
  - Attributed to canonical author **`[[רא''ש]]`**.
  - Standardized source note to **`333 Sources/רא''ש - הלכות קטנות הלכות תפילין - סימן טז.md`**.
  - Updated sheet embed link to `#רא''ש - הלכות קטנות הלכות תפילין - סימן טז`.

### 3. Source #20 (`מפניני הרב`)
- **Header in PDF**: `(20 מפניני הרב דף כ"ג`
- **Issue**: Unmapped sefer caused fallback tokenization to author `מפניני` and book `הרב`.
- **Resolution**:
  - Attributed to canonical author **`[[הרב צבי שכטר]]`**.
  - Standardized source note to **`333 Sources/הרב צבי שכטר - מפניני הרב - דף כ''ג.md`**.
  - Purged spurious fallback author **`222 Authors/מפניני.md`**.

---

## 2. Full Sheet Verification (20/20)

| # | Canonical Title | Author | Status | Notes |
|---|---|---|---|---|
| 1 | `תלמוד בבלי - מסכת מנחות - דף לו עמוד ב` | [[תלמוד בבלי]] | ✅ Verified | Anchor: `#דתניא` |
| 2 | `תלמוד בבלי - מסכת מועד קטן - דף יט עמוד א` | [[תלמוד בבלי]] | ✅ Verified | Anchor: `#תנו רבנן` |
| 3 | `תלמוד ירושלמי - מסכת מועד קטן - פרק ג דף פב טור א -ה''א` | [[תלמוד ירושלמי]] | ✅ Verified | Clean Yerushalmi citation |
| 4 | `תוספות - מסכת עירובין - דף צו עמוד א` | [[תוספות]] | ✅ Verified | Clean Tosafos citation |
| 5 | `תלמוד בבלי - מסכת ביצה - דף יד עמוד ב` | [[תלמוד בבלי]] | ✅ Verified | Anchor: `#משנה` |
| 6 | `תלמוד בבלי - מסכת ביצה - דף טו עמוד א` | [[תלמוד בבלי]] | ✅ Verified | Clean Bavli citation |
| 7 | `רבי ישראל מקרעמז - הגהות אשר''י מסכת ביצה - פרק א סימן כה הגהה ה` | [[רבי ישראל מקרעמז]] | ✅ Verified | Canonical author [[רבי ישראל מקרעמז]] |
| 8 | `רשב''א - שו''ת הרשב''א המיוחסות לרמב''ן - סימן רלז` | [[רשב''א]] | ✅ Verified | Multi-page crop (`p1_s8.png` + `p2_cont.png`), anchor: `#שאלה` |
| 9 | `רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קח` | [[רבי ישראל איסרלן]] | 🔧 **Fixed** | Attributed to Rav Yisrael Isserlein; audit flag cleared |
| 10 | `רא''ש - הלכות קטנות הלכות תפילין - סימן טז` | [[רא''ש]] | 🔧 **Fixed** | Attributed to the Rosh; removed Chagiz misattribution |
| 11 | `ריטב''א - חידושי הריטב''א מסכת מועד קטן - דף יט עמוד א` | [[ריטב''א]] | ✅ Verified | Clean Ritva citation |
| 12 | `רבי יעקב בן אשר - טור אורח חיים - סימן לא` | [[רבי יעקב בן אשר]] | ✅ Verified | Canonical author [[רבי יעקב בן אשר]] |
| 13 | `בית יוסף - אורח חיים - סימן לא` | [[בית יוסף]] | ✅ Verified | Canonical author [[בית יוסף]] |
| 14 | `שולחן ערוך - אורח חיים - סימן לא סעיף ב` | [[שולחן ערוך]] | ✅ Verified | Clean SA citation |
| 15 | `הגר''א - אורח חיים - סימן לא סעיף ב` | [[הגר''א]] | ✅ Verified | Anchor: `#וי"א כו׳` |
| 16 | `משנה ברורה - סימן לא סעיף ב` | [[משנה ברורה]] | ✅ Verified | Multi-page crop (`p3_s4.png` + `p4_cont.png`) |
| 17 | `רבי ישראל איסרלן - תרומת הדשן חלק ב - סימן קז` | [[רבי ישראל איסרלן]] | 🔧 **Fixed** | Attributed to Rav Yisrael Isserlein; audit flag cleared |
| 18 | `אגרות משה - חלק או''ח ה - סימן כד` | [[אגרות משה]] | ✅ Verified | Clean Igros Moshe citation |
| 19 | `הרב צבי שכטר - נפש הרב - דף קצ''ב` | [[הרב צבי שכטר]] | ✅ Verified | Canonical author [[הרב צבי שכטר]] |
| 20 | `הרב צבי שכטר - מפניני הרב - דף כ''ג` | [[הרב צבי שכטר]] | 🔧 **Fixed** | Attributed to Rav Schachter; audit flag cleared |
