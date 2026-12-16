# Audit Log: filtering water

**Date**: 2026-12-16
**Sheet**: [[filtering water]] (`111 Source Sheets/filtering water.md`)
**PDF**: `000 Source PDFs/filtering water.pdf`

## Summary of Fixes
1. **Source #2 (`מהר"י חאגיז - עץ חיים הקדמה לסדר מועד - מלאכת הבורר אות ז`)**:
   - Resolved fallback author `[[מהר''י]]` to canonical `[[רבי יעקב חגיז]]`.
   - Created `333 Sources/רבי יעקב חגיז - עץ חיים הקדמה לסדר מועד - מלאכת הבורר - אות ז.md`, updated embed in `111 Source Sheets/filtering water.md`, and deleted the old note (`222 Authors/מהר''י.md` kept as it is referenced by other sheets).
2. **Source #5 (`נשמת אדם חלק ב-ג (הלכות שבת ומועדים) כלל טז`)**:
   - Resolved fallback author `[[נשמת]]` to canonical `[[חיי אדם]]`.
   - Created `333 Sources/חיי אדם - נשמת אדם חלק ב-ג - כלל טז אות ה.md` (preserving `### ה`), updated embed in `111 Source Sheets/filtering water.md`, and deleted `333 Sources/נשמת - אדם חלק ב-ג כלל טז.md` and `222 Authors/נשמת.md`.
3. **Source #7 (`טל אורות ל"א ע"ב`)**:
   - Resolved fallback author `[[טל]]` to canonical `[[רבי יוסף אבן ג'וייא]]` (created `222 Authors/רבי יוסף אבן ג'וייא.md`).
   - Created `333 Sources/רבי יוסף אבן ג'וייא - טל אורות - ל''א ע''ב.md`, updated embed in `111 Source Sheets/filtering water.md`, and deleted `333 Sources/טל - אורות ל''א ע''ב.md` and `222 Authors/טל.md`.

## Script Patches (`999 Scripts/process_source_sheets.py`)
Added to `AUTHOR_CANONICAL_MAP`:
- `'מהר"י חאגיז'` / `"מהר''י חאגיז"` -> `'רבי יעקב חגיז'`
- `'נשמת אדם'` -> `'חיי אדם'`
- `'טל אורות'` -> `"רבי יוסף אבן ג'וייא"`

## Verification (8/8)
All 8 embeds in `111 Source Sheets/filtering water.md` resolve, all `### Heading` anchors exist, all `author` links exist in `222 Authors/`, all image crops exist in `444 Attachments/`, and 0 `Needs Audit` flags remain.
