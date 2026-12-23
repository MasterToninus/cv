# Quantum CV for an industry transition

[CV source](../../ai-tailored/2026-Cv-Tony-Industry-Quantum.tex) · [Four-track plan](../jobs-industry/README.md) · 23 December 2026 · **Approved by the author for reuse in quantum IT applications**

This English CV is a reusable starting point for roles in quantum IT. At the author’s request, the profile emphasises applying and broadening technical skills through intellectually challenging work. The author temporarily suspended the two-page limit when requesting the complete list of research visits. The opening page cites the DAC paper with `\cite{Luongo2025}`. The full reference is the first entry in the joint bibliography of conference and journal publications. No employer, current appointment, availability, hardware experience or quantum SDK proficiency is assumed.

The author directed the selection of projects, the profile, the funding and research sections, and the final layout. OpenAI Codex selected the material, drafted the English text, adapted the LaTeX and checked the sources and output. The starting point was `gen/Cv-Academic.tex` generated on 23 December 2026 (SHA-256 `2960c57bb1d13929acd95ff7ce8d615a8b1387e7517f9b989a6dafda630dc872`). The CV retains the academic column widths, headings, contact icons and entry macros. Local adjustments provide scalable fonts, print margins, variable entry spacing, plain titles when a link is unavailable and full-width research and publication sections. BibLaTeX assigns the numeric labels in citation order and links the first-page citation to the proceedings entry. No employer policy or submission is associated with this base.

## Research visits

The [research stays](../../data/cv.yaml) include ten collaborative visits at four universities and two thematic programmes. Lyon hosted six visits, Salerno two, Göttingen one and Leuven one. At the author’s request the Quantum CV omits the March 2023 visit to KU Leuven. It lists nine visits at three universities and both thematic programmes. The [author confirmation](../confirmed-data.md#research-stays-in-2026) covers the 2026 stays in Lyon and Fisciano. The dates for the programmes in Djursholm and Vienna describe attendance, which can be shorter than the programme itself.

## Teaching and scientific communication

The [activity register](../../data/activities.csv) and [public CV](https://www.antoniomiti.it/resume/) distinguish an invitation from a contributed talk or a poster. The local CV and website activity snapshots agreed on 23 December 2026. There are 17 invited and 18 contributed talks across all venues, plus two posters. Matching talk dates and locations to distinct workshop or conference records gives the following 13 events. No attendance-only events are counted as talks.

| Role | Workshops and conferences with a matching talk |
| --- | --- |
| 8 invited | Brescia, Vienna and Lyon (2022), Würzburg (2023), Caprarola, Turin and Lyon (2024), Rome (2025) |
| 5 contributed | Coimbra (2018), [Leuven](https://wis.kuleuven.be/events/archive/multisymplectic/multisymplectic-geometry) (2020), online EIMI (2021), Leuven (2023), Verona (2025) |

The Luxembourg poster and the Salerno mini-course are distinct from these 13 speaking engagements. The [organisation and teaching records](../../data/cv.yaml) identify two co-organised international workshops, a [reading seminar](https://www.antoniomiti.it/teaching/LFT-2024/) and a [doctoral course](https://www.antoniomiti.it/teaching/aqft-2025/). The 50 exercise-class hours are 15 + 15 + 15 + 5. The [eight-hour mini-course](https://www.antoniomiti.it/teaching/Obs-Constraint-2024/) was co-taught. The combined teaching record totals 58 hours across five assignments.

The [Google Scholar profile](https://scholar.google.com/citations?user=DWKPuJYAAAAJ&hl=en) for Antonio Michele Miti links to the author's homepage and names his co-authors. Its all-time column on 23 December 2026 reported 63 citations, h-index 4 and i10-index 2. These figures apply to the entire Scholar profile. Publication counts come from the bibliography, with the longer DAC preprint identified as a version of the same work.

## Evidence for the profile

- The previously reviewed Human Value CV supports the scope of the candidate's contribution to the DAC paper. Its approval applies only to that earlier version. The current CV separates the team's circuit comparison from the candidate's own programming projects. The paper's companion notebook is not claimed as personal code.
- The [coursework repository](https://github.com/MasterToninus/Computational-Physics-Exercise) identifies the determinant project as master's coursework. In the [CUDA report](https://github.com/MasterToninus/Computational-Physics-Exercise/blob/master/Condensation%20Algorithm%20in%20CUDA/Relazione/RelazioneAntonioMiti.tex), the timings cover computation of the pivot sequence on an Intel i5-3550 and a GeForce GTX 480. The author requested that the benchmark paragraph be omitted from this CV.
- The author removed the introductory Ising project from the Quantum base. The C++ entry now refers to numerical linear algebra in the determinant project.
- The [shared CV data](../../data/cv.yaml) support five jobs and three degrees. The Sapienza appointment ended in April 2026. The [doctoral course](https://www.antoniomiti.it/teaching/aqft-2025/) is credited as co-organisation. The historical TOEFL score is dated. The [activities snapshot](../../data/activities.csv) supplies training dates. The CINECA workshop is listed as training. Its old link returned 404.
- Two old employer links were omitted. The CST hostname did not resolve and the LCM site timed out. The separate Brescia IT assistance entry has different end dates in the YAML (October 2018) and the activities snapshot (November 2017). It is excluded pending clarification of coverage. The student placeholders are also excluded. No shared inputs were changed.

## Bibliography check on 23 December 2026

Pybtex read 15 distinct keys. DOI, URL and arXiv targets were checked against the sources below. Crossref confirms the journal ISSNs recorded in the database. The shared arXiv identifier for the two Luongo entries is intentional. The proceedings paper links to the extended version. The six journal citations use full author lists and DOI links from the shared bibliography. Their local issue data follow the sources below. The shared database is unchanged.

| Key | Source and finding |
| --- | --- |
| Luongo2025 | [Crossref](https://api.crossref.org/works/10.1109/DAC63849.2025.11132981) confirms Luongo, Miti, Narasimhachar and Sireesh in that order, 62nd ACM/IEEE DAC, June 2025, pp. 1–7, IEEE. The legacy DAC URL returns 404. The local citation supplies the missing pages, omits the conflicting ACM publisher field and links the [DOI](https://doi.org/10.1109/DAC63849.2025.11132981). IEEE returned HTTP 202 without article content. |
| Luongo2024 | [arXiv v1](https://arxiv.org/abs/2407.20167), 29 July 2024. Same title and author order. Use the identifier only as an eprint. The repeated page and ISBN fields are not valid metadata. |
| Miti2010 | [Thesis](https://github.com/MasterToninus/Bachelor-Thesis/blob/master/tesi.pdf) confirms the Italian title, institution and academic year. [Author-confirmed award date](../confirmed-data.md) is 30 November 2010. |
| Miti2015 | [DataCite](https://api.datacite.org/dois/10.13140/RG.2.1.4219.8805) confirms the author, year and “geometric approach to Peierls brackets”. The bibliography reads “geometrical”. ResearchGate denied direct access. The degree month comes from the YAML. |
| Miti2021b | [Institutional record](https://publicatt.unicatt.it/handle/10280/94031) and [arXiv v2](https://arxiv.org/abs/2105.05645). April 2021 is the degree month, May 2021 the initial arXiv deposit. The exact day was not independently verified. |
| Miti2020 | [Crossref](https://api.crossref.org/works/10.4310/JSG.2020.v18.n6.a6) and [arXiv v2](https://arxiv.org/abs/1906.08790) confirm JSG 18(6), 1751–1785, 2020. Month unconfirmed. Publisher access restricted. |
| Miti2021a | [Springer](https://link.springer.com/article/10.1007/s40574-020-00254-5) and [Crossref](https://api.crossref.org/works/10.1007/s40574-020-00254-5). Online 13 August 2020, issue June 2021, 14(2), 269–284. |
| Miti2021c | [Cambridge](https://doi.org/10.1017/S1446788720000518) and [arXiv v3](https://arxiv.org/abs/1805.01696). The CV uses sentence case for the title. Online 11 February 2021. The issue is June 2022, 112(3), 335–354, superseding the early pagination 1–20. |
| Miti2024 | [Crossref](https://api.crossref.org/works/10.1142/S0219199725500063) and [arXiv v1](https://arxiv.org/abs/2209.05836). Online 11 December 2024, issue October 2025, 27(8), article 2550006. The local November 2024 date and 1–48 pagination do not describe the issue. Publisher access restricted. |
| Blacker2024 | [SIGMA](https://sigma-journal.com/2024/061/) and [arXiv v3](https://arxiv.org/abs/2206.03137). Three authors, 3 July 2024, volume 20, article 061, 47 pages. Volume and article number are missing locally. |
| Miti2025 | [Crossref](https://api.crossref.org/works/10.1016/j.difgeo.2025.102272) and [arXiv v2](https://arxiv.org/abs/2506.00234). Volume 100, article 102272, September 2025 issue. July is the month of v2. The Elsevier page only returned a redirect notice. |
| Fiorenza2026 | [arXiv v1](https://arxiv.org/abs/2602.14702), 16 February 2026, preprint. The final word of the title is “algebroids”. The local title ends in “algebras”. |
| DAgostino2026, Miti2026, Basu2026 | The [author review](2026-Cv-Tony-Academic-Review.md) treats these as work in preparation. No public identifier or acceptance verified. The draft type conflicts with “forthcoming” and “to appear”. Excluded. |

## Build checks

YAML loading and the legacy `getactivities` validation passed. Certification, Other, Seminars and Teaching remain uncategorised by the generator. All four baseline documents compiled. The [standalone build](../build.md#standalone-documents) uses pdfLaTeX and Biber. All A4 pages were checked visually and by text extraction, including contact details, five jobs, three degrees, seven publication bylines, DOI targets and page numbering. The Poppler icon-name warnings concern the envelope and GitHub symbols. Contact labels and values extract correctly. The teaching assistant total of 30 hours covers the 2022 and 2023 editions only. The Lyon visits are separate from the Sapienza employment dates. The MSCA Seal of Excellence recognises a proposal. The separate Sapienza grant and the [CIVIS3i fellowship](https://civis3i.univ-amu.fr/en/antonio-michele-miti) are listed as funding. The fellowship dates follow the Sapienza appointment in the academic CV. [CORDIS](https://cordis.europa.eu/project/id/101034324) confirms Horizon 2020 MSCA COFUND support for the programme.
