# AI-assisted application documents

For an academic application use the standard `gen/Cv-Academic-Dossier.pdf`. Create an AI-tailored academic CV only when a specific requirement of the call rules out that PDF. Record the requirement and its source first. A routine rebuild of the standard Dossier needs no tailored copy.

See the [CV workflow](../AGENTS.md#tailoring-a-cv-for-a-position), [industry tracks](../docs/jobs-industry/README.md), [author-confirmed data](../docs/confirmed-data.md) and [review records](../docs/ai-tailored/README.md).

## Files

Use [the naming convention](../AGENTS.md#ai-document-filenames-and-versions) in this directory without subfolders.

```text
YYYY-Type-Organisation-Location-Sector[-Draft].tex
```

Sectors are `Acad`, `Quantum`, `HPC`, `Ai` and `IT`. Use `Base-NA` for a reusable base. Keep `-Draft` until the author finalises the document. Archive status alone establishes neither approval nor submission. A submitted application may retain a separate working draft here.

Use [cv-Ai-style.sty](cv-Ai-style.sty) for eligible new CV variants, subject to [format requirements](../docs/templates.md#shared-layout-for-tailored-cvs). Follow the [build guide](../docs/build.md#standalone-documents) for `build/ai-tailored/` at the repository root. Store notes in [docs/ai-tailored/](../docs/ai-tailored/README.md) and policy records in [docs/AI-policy-disclosure/](../docs/AI-policy-disclosure/README.md).

## Source index

The index records the purpose of each source and the review status documented for it. Earlier source and PDF fingerprints refer to the versions recorded at the time. The [pre-migration archive](https://github.com/MasterToninus/cv/tree/f28214a5fdf017284b67bc2173d4aff6e8ed73f0/ai-tailored) retains the original filenames.

### Academic CVs

| Source | Destination or use | Status | Record |
| --- | --- | --- | --- |
| [2026-Cv-Base-NA-Acad-Draft.tex](2026-Cv-Base-NA-Acad-Draft.tex) | Shared academic CV, October | Review draft | [Notes](../docs/ai-tailored/2026-Cv-Base-NA-Acad-Draft-Notes.md) |
| [2026-CvDossierFR-Base-NA-Acad-Draft.tex](2026-CvDossierFR-Base-NA-Acad-Draft.tex) | Academic dossier in French | Translation under review | [Notes](../docs/ai-tailored/2026-CvDossierFR-Base-NA-Acad-Draft-Notes.md) |
| [2026-Cv-Renyi-Budapest-Acad.tex](2026-Cv-Renyi-Budapest-Acad.tex) | Alfréd Rényi Institute · fellowship 29653 | Application completed | [Notes](../docs/ai-tailored/2026-Cv-Renyi-Budapest-Acad-Notes.md) |
| [2026-Cv-FirstPrinciples-remote-Acad-Draft.tex](2026-Cv-FirstPrinciples-remote-Acad-Draft.tex) | FirstPrinciples Foundation · AJO 33114 | Shelved draft | [Notes](../docs/AI-policy-disclosure/reviews/ajo-33114/cv.md) |
| [2026-Cv-UGA-Gieres-Acad-Draft.tex](2026-Cv-UGA-Gieres-Acad-Draft.tex) | Université Grenoble Alpes · Institut Fourier · QuanQual 1862947 | Local review copy. Application submitted | [Notes](../docs/ai-tailored/2026-Cv-UGA-Gieres-Acad-Draft-Notes.md) |
| [2026-Cv-MathJobsNovembre-Multisede-Acad.tex](2026-Cv-MathJobsNovembre-Multisede-Acad.tex) | MathJobs · November batch | Finalised shared CV | [Notes](../docs/ai-tailored/2026-MathJobs-November.md) |
| [2026-Cv-Masaryk-Brno-Acad-Draft.tex](2026-Cv-Masaryk-Brno-Acad-Draft.tex) | Masaryk University · 82295 | Review draft | [Notes](../docs/ai-tailored/2026-Cv-Masaryk-Brno-Acad-Draft-Notes.md) |
| [2026-Cv-NTU-Singapore-Acad.tex](2026-Cv-NTU-Singapore-Acad.tex) | Nanyang Technological University · R00026617 | Submitted | [Notes](../docs/ai-tailored/2026-Cv-NTU-Singapore-Acad-Notes.md) |
| [2026-Cv-StockholmUniversity-Stoccolma-Acad-Draft.tex](2026-Cv-StockholmUniversity-Stoccolma-Acad-Draft.tex) | Stockholm University · Lerheden 29102 | Review draft | [Notes](../docs/ai-tailored/2026-Cv-StockholmUniversity-Stoccolma-Acad-Draft-Notes.md) |
| [2026-Cv-UniBo-Bologna-Acad.tex](2026-Cv-UniBo-Bologna-Acad.tex) | Università di Bologna · HPQC master 6162 | Archived | — |
| [2026-Cv-UniWienIMPAN-ViennaVarsavia-Acad-Draft.tex](2026-Cv-UniWienIMPAN-ViennaVarsavia-Acad-Draft.tex) | January II · Universität Wien 29278 and IM PAN 1922 / 1920 | Review draft | [Notes](../docs/ai-tailored/2026-Cv-UniWienIMPAN-ViennaVarsavia-Acad-Draft-Notes.md) |
| [2026-Cv-URV-Tarragona-Acad-Draft.tex](2026-Cv-URV-Tarragona-Acad-Draft.tex) | Universitat Rovira i Virgili · Serra Húnter URV-LE-262-017 | Statement approved, CV under review | [Notes](../docs/ai-tailored/2026-Cv-URV-Tarragona-Acad-Draft-Notes.md) |

### Industry CVs

| Source | Destination or use | Status | Record |
| --- | --- | --- | --- |
| [2026-Cv-BarringtonJames-Napoli-Quantum.tex](2026-Cv-BarringtonJames-Napoli-Quantum.tex) | Barrington James · Quantum Application Engineer | Archived | — |
| [2026-Cv-Base-NA-Quantum.tex](2026-Cv-Base-NA-Quantum.tex) | Industry base · Quantum | Approved for reuse | [Notes](../docs/ai-tailored/2026-Cv-Base-NA-Quantum-Notes.md) |
| [2026-CvATS-Base-NA-IT.tex](2026-CvATS-Base-NA-IT.tex) | Software · ATS layout | Archived | — |
| [2026-Cv-DeepBlue-Roma-IT.tex](2026-Cv-DeepBlue-Roma-IT.tex) | Deep Blue · Data Analyst and Modeller | Approved | [Notes](../docs/AI-policy-disclosure/reviews/official-deepblue-data-analyst-modeller-2026/cv.md) |
| [2026-Cv-Eni-SanDonatoMilanese-HPC.tex](2026-Cv-Eni-SanDonatoMilanese-HPC.tex) | Eni · HPC hardware 33545 | Approved | [Notes](../docs/AI-policy-disclosure/reviews/official-eni-33545/cv.md) |
| [2026-Cv-Epigenesys-Roma-HPC.tex](2026-Cv-Epigenesys-Roma-HPC.tex) | Epigenesys · Scientific computing | Approved | [Notes](../docs/AI-policy-disclosure/reviews/official-epigenesys-calcolo-scientifico-2026/cv.md) |
| [2026-Cv-HumanValue-Milano-Quantum.tex](2026-Cv-HumanValue-Milano-Quantum.tex) | Human Value · Quantum Engineer 4494822366 | Approved | [Notes](../docs/ai-tailored/2026-Cv-HumanValue-Milano-Quantum-Notes.md) |
| [2026-Cv-Seceq-remote-IT-Draft.tex](2026-Cv-Seceq-remote-IT-Draft.tex) | Seceq · Junior Software Verification Engineer | Review draft | [Notes](../docs/ai-tailored/2026-Cv-Seceq-remote-IT-Draft-Notes.md) |
| [2026-Cv-Telespazio-Fucino-HPC.tex](2026-Cv-Telespazio-Fucino-HPC.tex) | Telespazio · Flight Dynamics R0034582 | Approved | [Notes](../docs/AI-policy-disclosure/reviews/official-telespazio-r0034582/cv.md) |

### Publication lists

| Source | Destination or use | Status | Record |
| --- | --- | --- | --- |
| [2026-Publications-Base-NA-Acad-Draft.tex](2026-Publications-Base-NA-Acad-Draft.tex) | Shared academic publication list, October | Review draft | — |
| [2026-Publications-BIMSA-Pechino-Acad.tex](2026-Publications-BIMSA-Pechino-Acad.tex) | BIMSA · Assistant Professor 29317 | Finalised | [Notes](../docs/ai-tailored/2026-MathJobs-November.md) |
| [2026-Publications-FirstPrinciples-remote-Acad-Draft.tex](2026-Publications-FirstPrinciples-remote-Acad-Draft.tex) | FirstPrinciples Foundation · AJO 33114 | Shelved draft | [Notes](../docs/AI-policy-disclosure/reviews/ajo-33114/publication-list.md) |
| [2026-Publications-IMPAN-Varsavia-Acad-Draft.tex](2026-Publications-IMPAN-Varsavia-Acad-Draft.tex) | IM PAN · Sierpiński 1922 and temporary positions 1920 | Review draft | [Notes](../docs/ai-tailored/2026-Publications-IMPAN-Varsavia-Acad-Draft-Notes.md) |
| [2026-Publications-Masaryk-Brno-Acad-Draft.tex](2026-Publications-Masaryk-Brno-Acad-Draft.tex) | Masaryk University · 82295 | Review draft | [Notes](../docs/ai-tailored/2026-Publications-Masaryk-Brno-Acad-Draft-Notes.md) |
| [2026-Publications-MathJobsNovembre-Multisede-Acad.tex](2026-Publications-MathJobsNovembre-Multisede-Acad.tex) | MathJobs · November batch | Finalised shared list | [Notes](../docs/ai-tailored/2026-MathJobs-November.md) |
| [2026-Publications-SDU-Odense-Acad.tex](2026-Publications-SDU-Odense-Acad.tex) | University of Southern Denmark · 4426 / MathJobs 29478 | Approved | [Notes](../docs/ai-tailored/2026-Publications-SDU-Odense-Acad-Notes.md) |
| [2026-Publications-UniWien-Vienna-Acad-Draft.tex](2026-Publications-UniWien-Vienna-Acad-Draft.tex) | Universität Wien · Burde 29278 | Review draft | [Notes](../docs/ai-tailored/2026-Publications-UniWien-Vienna-Acad-Draft-Notes.md) |

### References and portfolios

| Source | Destination or use | Status | Record |
| --- | --- | --- | --- |
| [2026-References-Masaryk-Brno-Acad-Draft.tex](2026-References-Masaryk-Brno-Acad-Draft.tex) | Masaryk University · 82295 | Review draft | [Notes](../docs/ai-tailored/2026-References-Masaryk-Brno-Acad-Draft-Notes.md) |
| [2026-Portfolio-BIP-Bari-Quantum.tex](2026-Portfolio-BIP-Bari-Quantum.tex) | BIP AI Lab · Quantum Data Scientist | Archived | — |
| [2026-Portfolio-Classiq-Napoli-Quantum.tex](2026-Portfolio-Classiq-Napoli-Quantum.tex) | Classiq · Quantum Application Developer | Archived | — |
