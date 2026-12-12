# emberquill_final_import_package

Second-pass quality audit. Nothing in the Emberquill application, in `Emberquill-imena-za-uvoz.json` or in the downloaded dataset was modified. Generated 2026-12-12T16:43:19Z.

## Exact results for the 710 original records

| | Count |
|---|---|
| Fully enriched (complete rules text from an open licence; licence review still needed) | 3 |
| Partially enriched (verified, facts only) | 387 |
| Ambiguous (candidates only, decision needed) | 25 |
| Unmatched | 295 |
| **Total** | 710 |
| Needing manual review (any reason) | 86 |

Manual-review reasons (no record has two): open_licence_identity_and_legal_review = 3, third_party_book_unknown_licence = 40, feat_category_differs_from_original = 14, alias_match_review_recommended = 4, ambiguous_candidates = 25.

| Category | Edition | Originals | Full | Partial | Ambiguous | Unmatched | Manual review |
|---|---|---|---|---|---|---|---|
| class | 2014 | 4 | 0 | 0 | 0 | 4 | 0 |
| class | 2024 | 1 | 0 | 0 | 0 | 1 | 0 |
| subclass | 2014 | 144 | 3 | 0 | 0 | 141 | 3 |
| subclass | 2024 | 66 | 0 | 0 | 0 | 66 | 0 |
| species | 2014 | 43 | 0 | 17 | 22 | 4 | 22 |
| species | 2024 | 16 | 0 | 10 | 0 | 6 | 0 |
| background | 2014 | 97 | 0 | 73 | 3 | 21 | 7 |
| background | 2024 | 12 | 0 | 12 | 0 | 0 | 0 |
| feat | 2014 | 122 | 0 | 104 | 0 | 18 | 0 |
| feat | 2024 | 205 | 0 | 171 | 0 | 34 | 54 |

## Additional records usable beyond the 710

2165 records (all 2014 rules, full text, open licence, category exists in Emberquill, not already in the bundled database, not from the SRD): background 26, class 1, feat 14, magic_item 1062, species 41, spell 926, subclass 95.

| Document | Publisher | Licence | Records | By category |
|---|---|---|---|---|
| Vault of Magic (`vom`) | Kobold Press | OGL-1.0a | 1062 | magic_item 1062 |
| Deep Magic for 5th Edition (`deepm`) | Kobold Press | OGL-1.0a | 515 | spell 515 |
| Tome of Heroes (`toh`) | Kobold Press | OGL-1.0a | 239 | background 19, feat 13, species 40, spell 91, subclass 76 |
| Spells That Don't Suck (`spells-that-dont-suck`) | Somanyrobots | CC-BY-4.0 | 180 | spell 180 |
| Deep Magic Extended (`deepmx`) | Kobold Press | OGL-1.0a | 64 | spell 64 |
| Warlock Zine (`wz`) | Kobold Press | OGL-1.0a | 43 | spell 43 |
| Kobold Press Compilation (`kp`) | Kobold Press | OGL-1.0a | 31 | spell 31 |
| Open5e Originals (`open5e`) | Open5e | OGL-1.0a | 22 | background 2, species 1, spell 2, subclass 17 |
| Tal'dorei Campaign Setting (`tdcs`) | Green Ronin Publishing | OGL-1.0a | 7 | background 5, feat 1, subclass 1 |
| Black Flag SRD (`bfrd`) | Kobold Press | CC-BY-4.0 | 2 | class 1, subclass 1 |

Not counted: 2955 creatures (Emberquill has no creature category), 1053 Advanced 5th Edition records, 309 records without a document (unknown licence), 881 SRD records that are name/structure variants of what the app already contains, 1584 already in the bundled database by name, 101 without description text. Name matching against the bundled database is exact on the normalised name, so a small number of already-present items under a different name may still be counted as additional.

## Files

| File | Content |
|---|---|
| `verified_matches.json` | 390 records with evidence, checks, confidence, source, publisher, edition, licence, enrichment level, review reasons |
| `ambiguous_matches.json` | 25 records with all candidates and what would resolve them |
| `unmatched_records.json` | 295 records with hypotheses and suggested sources |
| `expanded_content_catalog.json` | 9672 downloaded records by category, with licensing class and `usable_for_integration` |
| `source_registry.json` | sources, publishers, licences, attribution, restrictions; defines the four licensing classes |
| `coverage_report.json` | exact counts |
| `integration_mapping.json` | how each source field maps to the Emberquill model (34 rows; unresolved ones marked) |
| `validation_report.json` | the programmatic checks and their results |

## Licensing classes (record level)

- `redistributable_with_conditions`: 3 (Tal'dorei subclasses, OGL 1.0a)
- `factual_metadata_only`: 372 (a source exists, but only facts may be recorded; text stays copyrighted)
- `requires_permission`: 198 (unmatched, tagged official/setting/playtest: copyrighted text with no open licence)
- `unknown_licence`: 137 (Arcana Unleashed and World of Warcraft matches, and unmatched homebrew/unverified records)

## What changed from the first pass

- +4 verified (PHB background variants whose name appears in parentheses: Gladiator, Guild Merchant, Knight, Pirate).
- +3 ambiguous (Spy: two books; Gate Urchin and Initiate: the only candidate differs by one added word).
- 40 matches to Arcana Unleashed / World of Warcraft are no longer silently `high`: they are flagged for review because those publishers' licence is unknown.
- 14 feats whose category in the original (Dragonmark) differs from the source (General) are flagged.
- Records are classified as full only when every feature carries its own description.
- SRD records are no longer counted as additional content (first-pass catalog implied 3,046 usable; the correct number is 2165).
- Catalog `ruleset` is now only '2014', '2024' or null (the first pass used 'other:...' strings).

## Limits

- A name match proves existence, edition and book, not identical mechanics.
- 387 verified records contain no description, features or levels.
- The original export has no source field, which is why 25 records stay ambiguous.
- Publishers of community book codes are inferred from the book title (flagged).
- Open Game Licence content needs legal review before it goes into anything you distribute.
- Validation is programmatic and mine: the independent re-match uses exact normalised names only, and licences are as listed by Open5e, not confirmed on the publishers' pages.
