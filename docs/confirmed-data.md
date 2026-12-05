# Author-confirmed CV data

These corrections and clarifications were supplied directly by Antonio Michele Miti on **4 November 2026**, following the comparison of generated CVs, tailored documents, YAML, CSV, and BibTeX data. The source for this record is the author's confirmation in the CV-maintenance conversation.

## Teaching and course dates

| Record | Author-confirmed instruction |
| --- | --- |
| Elements of Higher Geometry, 2017 | **15 teaching hours** |
| Differential Topology and Geometry, 2018 | **5 teaching hours** |
| Diffeological field-theory course, 2024 | Use **19 December 2024** as the end date |
| Introduction to pAQFT on flat spacetime, 2025 | Use **20 December 2025** as the end date |

For the two course end dates, the author instructed us to use the later date found in the compared records. This records that editorial choice; it is not an independently certified date. Correcting the two teaching-hour entries preserves the existing total of **58 hours**.

## Research stays in 2026

The author confirmed that the following stays took place as previously scheduled:

- Camille Jordan Institute, Lyon: **March–July 2026**.
- Università degli Studi di Salerno, Fisciano: **February 2026**.

These confirmations supersede the pending `Scheduled` flags for those two records. They do not confirm other activities that were listed only as planned.

## Bachelor's degree and peer-review service

- The bachelor's degree in Physics was awarded on **30 November 2010**.
- The location typo **`Ialy` → `Italy`** is approved for correction.
- The author's peer-review service also includes **Differential Geometry and its Applications (DGA)**. No journal-specific start date was supplied for DGA; the addition must not imply one.

## Doctoral scholarship: distinct dates

The author clarified two separate events:

- The doctoral-scholarship competition was won in **November 2016**.
- The scholarship contract began in **January 2017**.

Keep these details in this documentation. The existing scholarship entry in `data/cv.yaml`, **January 2017–March 2021**, remains unchanged as requested by the author.

That recorded funding interval comprises **51 months**: the first **21 months at UCSC** (January 2017–September 2018), followed by **30 months at KU Leuven** (October 2018–March 2021). The broader doctoral-study interval, **November 2016–April 2021**, describes admission/study through the defence and must not be substituted for the funded contract period.

## Approved spelling and list formatting

The author confirmed the spelling **Peierls**. The bibliography spelling
`Peierels` was corrected accordingly. Mechanical English typos were also
corrected: `62st` to `62nd` and `Pubblications` to `Publications`.

The referee-journal list uses semicolons between journals and consistent ISSN
labels. DGA's ISSN **0926-2245** comes from the existing journal metadata in
`data/publications.bib`; no journal-specific referee start date is inferred.

## Restored project and organizer details — 5 November 2026

The author approved restoring the MultiSymORI project name and its focus on
multisymplectic observables, reduction, and numerical integrators, together
with the MSCA-H2020 cofund acknowledgement.

The author also approved restoring the named co-organizers in the shared
event descriptions: Marco D'Agostino for the 2024 reading seminar; Leonid
Ryvkin and Casey Blacker for the January 2024 workshop; and Marco Zambon for
the September 2020 workshop. The January 2024 workshop retains its online
format, and the September 2020 workshop retains the explanation of the
COVID restrictions.

Generated academic entries display dates at month/year precision, including
**11/2010** for the bachelor's degree. The exact author-confirmed award date,
**30 November 2010**, remains in the source data; formatting does not change
that historical fact. Research-stay ranges and single-digit months use the
same numeric display convention.

## Dossier referees — 6 December 2026

The saved dossier selection is, in this order: Mauro Spera, Marco Zambon,
Christian Blohmann, Domenico Fiorenza, Alessandra Frabetti, Luca Vitagliano,
and Tilmann Wurzbacher. All contacts, including Frabetti, are canonical
records in `ref`; `dossier_referees` selects them through YAML aliases.
Frabetti is also available to the generic Academic CV through this shared list.

The author requested relationship descriptions directly in `info`, replacing
the old spacing commands. The separate `role` key was removed. Contact spacing
belongs in the templates. The saved source describes Wurzbacher as an external
PhD-thesis reviewer and examination committee member; that description is
retained without alteration. Referees is a standalone final dossier
section on a new page and has its own table-of-contents entry.

Relationship labels for Spera (PhD Advisor and Postdoctoral Mentor), Zambon
(PhD Advisor), and Blohmann, Fiorenza and Frabetti (Postdoctoral Mentor) are
documented in the [archived, author-supplied ERC CV](../old-tailored/2027-Cv-Tony-ERC.tex).
The author explicitly selected **Research Visit Host** for Vitagliano in this
maintenance conversation.

The author also clarified Frabetti's description in a PDF annotation:
**Postdoctoral mentor during the secondment phase of my CIVIS-3i postdoctoral
fellowship.** This wording is stored in the shared `info` field.

Public contacts were checked against institutional sources on 6 December 2026:

- [Spera's department directory](https://dipartimenti.unicatt.it/dmf-staff-professori-e-ricercatori)
  confirms the UCSC affiliation, full-professor title and existing email.
- [Zambon's institutional profile](https://www.kuleuven.be/wieiswie/en/person/00096206)
  replaces the retired `perswww` contact URL; the KU Leuven affiliation and email remain.
- [Blohmann's institutional personal page](https://people.mpim-bonn.mpg.de/blohmann/)
  confirms permanent research employment and `blohmann@mpim-bonn.mpg.de`, replacing
  the malformed address in the source.
- [Sapienza's department directory](https://www.mat.uniroma1.it/it/elenco-docenti?femail=&fnome=Fiorenza&frole=&pcurrentpage=)
  supplies `domenico.fiorenza@uniroma1.it`. The older alias was not established
  to be invalid; the author approved using the currently published address.
- [Frabetti's institutional page](https://math.univ-lyon1.fr/~frabetti/) and
  [ICJ directory](https://math.univ-lyon1.fr/icj/annuaire-des-personnels/)
  confirm her affiliation, **Maîtresse de conférences** title and
  `frabetti@math.univ-lyon1.fr`.
- [Vitagliano's institutional profile](https://docenti.unisa.it/020878/en/home)
  confirms **Full Professor**, replacing the old associate-professor label;
  the existing Salerno affiliation and email remain.

Zambon's displayed **Full Professor** label follows the author's explicit
instruction. The [Dutch institutional profile](https://www.kuleuven.be/wieiswie/nl/person/00096206)
and the CV consulted in this check state **Professor (hoogleraar)**;
[KU Leuven HR terminology](https://admin.kuleuven.be/personeel/english/salary/salary_ap.html)
distinguishes this from **Full professor (gewoon hoogleraar)**. The displayed
label is therefore recorded as author-specified, not independently verified
as a current full-professor appointment.

[Data documentation](../data/README.md) · [Documentation index](README.md)
