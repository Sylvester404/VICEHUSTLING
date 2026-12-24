# Brazilian Portuguese (pt-BR) and units: patch for 1.7.1

`vicehustling-i18n-ptBR.patch` is a patch against the `scripts` folder of **VICEHUSTLING 1.7.1**
(`VICEHUSTLING-1.7.1-source.zip`). It is not applied in this repo, because the repo holds only
the release zips. Apply it to the unzipped `scripts` folder:

    cd VICEHUSTLING-1.7.1-source/scripts
    patch -p1 < vicehustling-i18n-ptBR.patch

What it adds:

- `lib/drug_i18n.luau`: the mod's languages. English is the source and the fallback (the English
  sentence is the key), so a missing sentence shows in English and cannot break a script.
- `lib/drug_language.luau`: `language = "auto"` (follows the game) or a pinned tag such as `"pt-BR"`,
  `accents`, and `units`.
- `lib/drug_loc_pt_BR.luau`: Brazilian Portuguese for the TRAP app, HUD, tips, tutorial and the
  Plug's calls. `lib/drug_loc_pt_BR_imperial.luau` swaps grams for ounces and pounds.
- `units = "auto"` follows the game's own settings (`MISC::SHOULD_USE_METRIC_MEASUREMENTS`,
  `MISC::_SHOULD_USE_METRIC_WEIGHT`): distances in m/km or ft/mi, weights in grams or ounces/pounds.
- Hooks in `drug_menu`, `drug_ui`, `drug_trap` and `drug_phone` that pass their text through the
  language layer (row labels from the other scripts, including names with numbers, are matched
  by template).

Not translated: text that the other scripts (`drug_cook`, `drug_plug`, `drug_orders`, ...) put
on screen themselves. For another language, copy `drug_loc_pt_BR.luau` to `drug_loc_<tag>.luau`.
