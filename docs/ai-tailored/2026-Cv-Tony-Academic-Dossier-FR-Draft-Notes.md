# French academic dossier translation

Prepared on 7 December 2026 as a French translation of the academic dossier, at the author's request. This is a draft pending author review; no application, submission, commit or publication is implied.

## Source and scope

The [French source](../../ai-tailored/2026-Cv-Tony-Academic-Dossier-FR-Draft.tex) derives from a fresh `academic-dossier` generation using the repository's current local YAML, activities snapshot and bibliography with reference date `2026-12-07`. Its source layout is [`Cv-Academic-Dossier_tmpl.tex`](../../tmpl/Cv-Academic-Dossier_tmpl.tex). Generation took place in a temporary working directory, leaving shared inputs and generated repository outputs unchanged.

This is a translation, not a position-specific selection or factual update. All 48 CV entries, 122 activity records, 15 citation keys, numeric date ranges and source hyperlinks were preserved. Seven scientific referees are retained. The source's activity selection and numerical counters were not reinterpreted.

Headings, explanatory prose, roles, countries, date labels and bibliography descriptors were translated into French. Publication, thesis and activity-event titles remain in their original languages, as do official institution/project names where appropriate. Course titles in the teaching section were translated. Personal statements and qualifications were translated without adding a claim of French degree equivalence or current employment.

## Layout and validation

- YAML loading and the legacy `getactivities` helpers passed.
- The French PDF was compiled with pdfLaTeX, Biber, and repeated pdfLaTeX passes.
- All 15 citations resolved; all 196 distinct external PDF link destinations match the freshly compiled English source.
- The final PDF has 12 pages, with no empty body pages, unresolved references, or overfull boxes in the final log.
- All final pages were rendered for visual inspection; headings, French accents, reference layout, index and page numbering were checked.
- French Babel/BibLaTeX labels and Latin Modern fonts provide French typography and searchable accented text. Short entries remain together; activity-table widths and spacing were adjusted to prevent overflow and near-empty continuation pages. Hyperlinks remain active without visible frames.

Compile from `ai-tailored/` using the [standalone build instructions](../build.md#standalone-documents). The bibliography remains `../data/publications.bib`; PDF, extracted text and auxiliary files are stored under the local ignored `ai-tailored/build/` directory, using the same filename stem.

## Factual and technical limits

No external publication-metadata or status verification was performed for this translation. Existing bibliography dates, publication categories, draft statuses and wording such as `forthcoming`/`to appear` were retained; this document does not resolve any underlying inconsistency. The generator's existing warning about uncategorized `Certification`, `Other`, `Seminars` and `Teaching` activity types was retained, so this translation contains the dossier's generated selection rather than every row of the activities snapshot. Existing BibLaTeX fallback-driver and font-shape warnings are non-fatal; their rendered output was inspected.

## Input fingerprints

SHA-256 fingerprints of the inputs used on the preparation date:

| Repository file | SHA-256 |
| --- | --- |
| `data/cv.yaml` | `b32e4c160bcf7a717737652785ed029cce4ba1ed62f09480aceb2a80d6452c08` |
| `data/activities.csv` | `72b50a0f8f2d3407ab27f58dfcba491363f14d9cb5e5ec5223122fb20fd503d9` |
| `data/publications.bib` | `979416bc69d458d7add5d64b4338d0ba2830500f8e7cd3790284b41241c7049e` |
| `tmpl/Cv-Academic-Dossier_tmpl.tex` | `b0b8c410677390f64b1e451cb4f7120482aae477f0c64eb446953b8e545e514a` |
| `tmpl/helpers/academic_macros.tex` | `32dc77fbf2d881c80e3570907ca128f22cc4d8da2e536852b5e183908af5d315` |
| `tmpl/helpers/additional_information.tex` | `9e00dfb036faa9822a9c5034a9c4ace3ee7c19efe06d0fc9bf36315f03d21f4f` |

The original generated English TeX fingerprint was `de86280e1162cb62e6bddcc166ef13a02a9d567cce9ac1c2e629958068582081`. The translation was prepared with OpenAI Codex and reviewed for translation fidelity and rendered layout.
