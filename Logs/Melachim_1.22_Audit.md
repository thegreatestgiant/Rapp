# Melachim 1.22 Audit Log

**Date:** 2026-12-17  
**Sheet:** [melachim 1.22.md](file:///home/sean/Obsidian/Rapp/111%20Source%20Sheets/melachim%201.22.md)  
**PDF:** [melachim 1.22.pdf](file:///home/sean/Obsidian/Rapp/000%20Source%20PDFs/melachim%201.22.pdf)  
**Result:** 22/22 sources verified (0 `Needs Audit` flags, all embeds, headings, authors, and image crops valid).

## Issues Found & Fixed

1. **Body Text Leaked into Location / Filenames (#2–#19)**
   - In `melachim 1.22.pdf`, the first line of body text was merged into the citation header, producing 18 overly long, corrupted filenames (including garbled cantillation/nikkud ASCII in #2 and #4, and a `File name too long` error on #3).
   - Stripped the leaked body text from all 18 source notes, moved their `444 Attachments/` image crops to clean `[Author] - [Book] - [Location].md` notes, deleted the 18 corrupted notes, and updated all embeds in `melachim 1.22.md`.
2. **Spurious Author on #8 (`ספר עשרה`)**
   - `ספר עשרה מאמרות - מאמר חקור דין - חלק ד פרק טז` was misparsed as author `ספר עשרה`.
   - Replaced with canonical author `רבי מנחם עזריה מפאנו` (`עשרה מאמרות - מאמר חקור דין - חלק ד פרק טז`), created `222 Authors/רבי מנחם עזריה מפאנו.md`, and deleted `222 Authors/ספר עשרה.md`.
3. **Same-Location Disambiguation (#6 & #7, #12 & #14)**
   - #6 and #7 (`תלמוד בבלי - מסכת סנהדרין - דף פט עמוד א`) partitioned under `### מלכים א׳ כ''ב ויאמר יהושפט` and `### המתנבא מה שלא שמע`.
   - #12 and #14 (`תלמוד בבלי - מסכת סנהדרין - דף קב עמוד ב`) partitioned under `### אמר רב נחמן אחאב שקול היה` and `### ויצא הרוח ויעמד לפני ה׳`.

## Script Patches (`999 Scripts/process_source_sheets.py`)

- Added UTF-8 byte-length truncation (`<= 240` bytes) for `file_base` in `process_source()` to prevent `OSError: [Errno 36] File name too long` on Hebrew filenames.
- Added `'עשרה מאמרות'` and `'ספר עשרה מאמרות'` -> `('רבי מנחם עזריה מפאנו', 'עשרה מאמרות')` to `RESPONSA_SPECIAL_MAP`.
