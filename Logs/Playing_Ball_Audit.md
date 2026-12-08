# Playing Ball Source Sheet Audit (`playing ball.md`)

**Date**: 2026-12-08
**Sheet**: [[playing ball]] (`000 Source PDFs/playing ball.pdf`)
**Status**: Completed (16/16 sources verified, 0 broken links, 0 remaining audit flags)

---

## Stage 1: Vault & Sheet Fixes

### Flagged Sources Resolved (`⚠️ (Needs Audit)`)
1. **Source 8**: `שו''ת באר - משה חלק ב - סימן כז`
   - **Issue**: Unmapped responsa title `שו"ת באר משה (שטרן)` fell back to token `שו''ת באר`.
   - **Fix**: Attributed to `[[הרב משה שטרן]]`, book `שו''ת באר משה`, location `חלק ב סימן כז`. Renamed note to `הרב משה שטרן - שו''ת באר משה - חלק ב סימן כז.md`, created `222 Authors/הרב משה שטרן.md`, cleared audit flags, updated master sheet embed, and deleted `222 Authors/שו''ת באר.md`.
2. **Source 12**: `עלי - תמר מסכת תענית - פרק ד הלכה ה`
   - **Issue**: Unmapped Yerushalmi commentary `עלי תמר` fell back to token `עלי`.
   - **Fix**: Attributed to `[[הרב יששכר תמר]]`, book `עלי תמר מסכת תענית`, location `פרק ד הלכה ה` (preserving DH `### וי"א שהיו משחקים בכדור`). Renamed note to `הרב יששכר תמר - עלי תמר מסכת תענית - פרק ד הלכה ה.md`, created `222 Authors/הרב יששכר תמר.md`, cleared audit flags, updated master sheet embed, and deleted `222 Authors/עלי.md`.
3. **Source 13**: `Sefaria - Jerusalem Talmud Taanit 4-5, Heinrich W. Guggenheimer, 1999-2015`
   - **Issue**: Pattern C English parser treated platform `Sefaria` as the author instead of translator/author `Heinrich W. Guggenheimer`.
   - **Fix**: Attributed to `[[Heinrich W. Guggenheimer]]`, book `Jerusalem Talmud Taanit`, location `4-5`. Renamed note to `Heinrich W. Guggenheimer - Jerusalem Talmud Taanit - 4-5.md`, created `222 Authors/Heinrich W. Guggenheimer.md`, cleared audit flags, updated master sheet embed, and deleted `222 Authors/Sefaria.md`.
4. **Source 14**: `קרבן - העדה מסכת תענית - פרק ד הלכה ה`
   - **Issue**: Unmapped Yerushalmi commentary `קרבן העדה` fell back to token `קרבן`.
   - **Fix**: Attributed to `[[רבי דוד פרענקל]]`, book `קרבן העדה מסכת תענית`, location `פרק ד הלכה ה` (preserving DH `### שהיו משחקין בכדור`). Renamed note to `רבי דוד פרענקל - קרבן העדה מסכת תענית - פרק ד הלכה ה.md`, created `222 Authors/רבי דוד פרענקל.md`, cleared audit flags, updated master sheet embed, and deleted `222 Authors/קרבן.md`.

---

## Stage 2: Root Cause Patches (`999 Scripts/process_source_sheets.py`)
1. Added `'הרב משה שטרן'`, `'הרב יששכר תמר'`, `'רבי דוד פרענקל'`, and `'Heinrich W. Guggenheimer'` to `ALL_KNOWN_AUTHORS`.
2. Added `'שו"ת באר משה (שטרן)'` / `'שו"ת באר משה'` / `'באר משה'`, `'עלי תמר'`, and `'קרבן העדה'` to `RESPONSA_SPECIAL_MAP`.
3. Added Sefaria citation handling in English Pattern C (`parse_citation`) so `Sefaria, <Book Location>, <Author/Translator>, <Year>` extracts the actual author/translator and splits `Book` and `Location`.
4. Extended `loc_match` in `RESPONSA_SPECIAL_MAP` handling to recognize `חאו"ח`, `חיו"ד`, `חחו"מ`, `חאבהע"ז` prefixes cleanly.
