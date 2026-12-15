# Seforim Source Sheet Audit

## Summary
Audited `111 Source Sheets/seforim.md` (`000 Source PDFs/seforim.pdf`, Subject: *Gemara*, Fall 2026 Final) — 13 embedded sources across 2 pages.

1. **Resolved Flagged Fallback Authors & Corrupted Titles**:
   - **Source #5 (`הגאב"ד הגאון הגדול רבי בן ציון הכהן קוק - ראש בית הוראה הכללי ירושלים, גאב"ד אבי עזרי פתח תקוה`)**:
     - *Issue*: Unmapped author caused fallback to token `הגאב"ד`, creating corrupted note `333 Sources/הגאב''ד - הגאון הגדול רבי בן ציון הכהן קוק - ראש בית הוראה הכללי ירושלים' גאב''ד אבי עזרי.md` and spurious author note `222 Authors/הגאב''ד.md`.
     - *Resolution*: Attributed to canonical author **`[[הרב בן ציון הכהן קוק]]`** (Rosh Beit Horaah HaKlali Yerushalayim, Gaavad Aviezeri Petach Tikva). Created canonical author file [`222 Authors/הרב בן ציון הכהן קוק.md`](file:///home/sean/Obsidian/Rapp/222%20Authors/%D7%94%D7%A8%D7%91%20%D7%91%D7%9F%20%D7%A6%D7%99%D7%95%D7%9F%20%D7%94%D7%9B%D7%94%D7%9F%20%D7%A7%D7%95%D7%A7.md). Replaced note with [`333 Sources/הרב בן ציון הכהן קוק - תשובה - פרשת הקטורת.md`](file:///home/sean/Obsidian/Rapp/333%20Sources/%D7%94%D7%A8%D7%91%20%D7%91%D7%9F%20%D7%A6%D7%99%D7%95%D7%9F%20%D7%94%D7%9B%D7%94%D7%9F%20%D7%A7%D7%95%D7%A7%20-%20%D7%AA%D7%A9%D7%95%D7%91%D7%94%20-%20%D7%A4%D7%A8%D7%A9%D7%AA%20%D7%94%D7%A7%D7%98%D7%95%D7%A8%D7%AA.md), and purged spurious `222 Authors/הגאב''ד.md`.
   - **Source #13 (`שו"ת רבבות אפרים ח"ד סימן ריג`)**:
     - *Issue*: `רבבות אפרים` was in `get_all_known_authors()` but missing from `RESPONSA_SPECIAL_MAP` and `AUTHOR_CANONICAL_MAP`, causing the sefer name to be treated as the author (`[[רבבות אפרים]]`) with `book: "מקור"`, creating `333 Sources/רבבות אפרים - מקור - ח''ד סימן ריג.md` and spurious `222 Authors/רבבות אפרים.md` instead of linking to existing canonical author [`222 Authors/רב אפרים גרינבלט.md`](file:///home/sean/Obsidian/Rapp/222%20Authors/%D7%A8%D7%91%20%D7%90%D7%A4%D7%A8%D7%99%D7%9D%20%D7%92%D7%A8%D7%99%D7%A0%D7%91%D7%9C%D7%98.md).
     - *Resolution*: Replaced note with [`333 Sources/רב אפרים גרינבלט - שו''ת רבבות אפרים - ח''ד סימן ריג.md`](file:///home/sean/Obsidian/Rapp/333%20Sources/%D7%A8%D7%91%20%D7%90%D7%A4%D7%A8%D7%99%D7%9D%20%D7%92%D7%A8%D7%99%D7%A0%D7%91%D7%9C%D7%98%20-%20%D7%A9%D7%95''%D7%AA%20%D7%A8%D7%91%D7%91%D7%95%D7%AA%20%D7%90%D7%A4%D7%A8%D7%99%D7%9D%20-%20%D7%97''%D7%93%20%D7%A1%D7%99%D7%9E%D7%9F%20%D7%A8%D7%99%D7%92.md) (preserving Dibur Hamatchil `### להכין הגמרא פתוחה`), and purged spurious `222 Authors/רבבות אפרים.md`.
2. **Embed and Link Verification**:
   - Updated [`111 Source Sheets/seforim.md`](file:///home/sean/Obsidian/Rapp/111%20Source%20Sheets/seforim.md) with corrected embed targets and removed the `⚠️ (Needs Audit)` badge on Source #5.
   - Verified all 13 sources have existing `.md` notes, matching `#` headline anchors, valid canonical `222 Authors/` notes, and valid image crop embeds in `444 Attachments/`.
   - Checked cross-sheet references: none of the 13 sources are shared with other sheets.
3. **Multi-Page Continuation Integrity**:
   - Source #7 (`ב''ח - יורה דעה - סימן רעז`): Verified multi-page continuation crop `seforim_p2_cont.png` properly embedded alongside `seforim_p1_s7.png`.
4. **Script Root-Cause Patches (`999 Scripts/process_source_sheets.py`)**:
   - Added `'הרב בן ציון הכהן קוק'`, `'רבי בן ציון הכהן קוק'`, `'רב אפרים גרינבלט'`, and `'רבבות אפרים'` to `KNOWN_AUTHORS`.
   - Added canonical mappings for `הרב בן ציון הכהן קוק` and `רבבות אפרים` (`רב אפרים גרינבלט`) in `AUTHOR_CANONICAL_MAP`.
   - Added `רבבות אפרים`, `שו"ת רבבות אפרים`, `שו''ת רבבות אפרים`, and `ספר רבבות אפרים` to `RESPONSA_SPECIAL_MAP` mapped to `('רב אפרים גרינבלט', "שו''ת רבבות אפרים")`.
   - Verified via `parse_citation()` that both headers parse cleanly with `audit_needed=False`.
5. **Result**: **13/13 sources fully verified, 0 audit flags, 0 broken embeds, 0 missing images, 0 spurious author notes.**

---

## Full Sheet Verification (13/13)

| # | Canonical Title | Author | Status | Notes |
|---|---|---|---|---|
| 1 | `תלמוד בבלי - מסכת שבת - דף ה עמוד א וב` | [[תלמוד בבלי]] | ✅ Verified | Clean Bavli citation |
| 2 | `ר''ן - חדושי הר''ן מסכת שבת - דף ה עמוד ב` | [[ר''ן]] | ✅ Verified | Anchor: `#הופכו על הכתב` |
| 3 | `שולחן ערוך - אורח חיים - סימן קלט סעיף ה` | [[שולחן ערוך]] | ✅ Verified | Clean SA citation |
| 4 | `משנה ברורה - סימן קלט ס''ק כא - כב` | [[משנה ברורה]] | ✅ Verified | Clean MB citation |
| 5 | `הרב בן ציון הכהן קוק - תשובה - פרשת הקטורת` | [[הרב בן ציון הכהן קוק]] | 🔧 **Fixed** | Attributed to Rav Ben Tzion HaKohen Kook; audit flag cleared |
| 6 | `רבי יעקב בן אשר - יורה דעה - סימן רעז` | [[רבי יעקב בן אשר]] | ✅ Verified | Canonical Tur citation |
| 7 | `ב''ח - יורה דעה - סימן רעז` | [[ב''ח]] | ✅ Verified | Anchor: `#כתב היריעה וכו׳`; multi-page crop (`p1_s7.png` + `p2_cont.png`) |
| 8 | `שולחן ערוך - יורה דעה - סימן רפב סעיף ה` | [[שולחן ערוך]] | ✅ Verified | Clean SA citation |
| 9 | `ערוך השולחן - יורה דעה - סימן רפב סעיף יא` | [[ערוך השולחן]] | ✅ Verified | Clean Aruch HaShulchan citation |
| 10 | `ש''ך - יורה דעה - סימן רעז ס''ק א` | [[ש''ך]] | ✅ Verified | Anchor: `#יהפוך הכתב למטה` |
| 11 | `ערוך השולחן - יורה דעה - סימן רעז סעיף ב` | [[ערוך השולחן]] | ✅ Verified | Clean Aruch HaShulchan citation |
| 12 | `חיד''א - ברכי יוסף יורה דעה - סימן רעז ס''ק ב` | [[חיד''א]] | ✅ Verified | Clean Chida citation |
| 13 | `רב אפרים גרינבלט - שו''ת רבבות אפרים - ח''ד סימן ריג` | [[רב אפרים גרינבלט]] | 🔧 **Fixed** | Attributed to Rav Ephraim Greenblatt; anchor `#להכין הגמרא פתוחה` |
