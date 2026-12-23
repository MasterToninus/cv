# Industry CVs for a career change

Maintain four reusable CVs. Choose the one that best matches the work in the vacancy. If its facts are current and it meets the employer's requirements, use the approved version as it stands. A new employer alone is no reason to create a new TeX file.

## Four starting points

| Track | What a reader should see first | Evidence to use and limits | Status |
| --- | --- | --- | --- |
| Quantum | Quantum algorithms, circuit design and resource estimation | Lead with the DAC paper and the candidate's contribution to circuit design and verification. Use C++ and CUDA projects to demonstrate implementation. Credit shared work accurately. | [Approved on 23 December 2026](../../ai-tailored/2026-Cv-Base-NA-Quantum.tex) · [Review notes](../ai-tailored/2026-Cv-Base-NA-Quantum-Notes.md) |
| Scientific Computing / HPC | Numerical methods, parallel programming and performance | Lead with CPU and GPU timings for determinant computation and the Ising simulations. Explain the test conditions. Distinguish CUDA coursework from cluster support and production HPC experience. | Planned |
| AI Engineer | Implementing and evaluating software that uses models | Start with a documented implementation, the candidate's role and how the output was evaluated. Until a suitable example is verified, foreground scientific programming and mathematical modelling. Using an AI assistant alone does not demonstrate ML engineering. | Planned |
| General IT | Software development or data science | Keep one base. For programming, lead with code, tests, Java training and Linux support. For data roles, bring numerical experiments, Monte Carlo methods and analysis forward. Keep both emphases tied to actual projects. | Planned |

## Quantum layout

The author approved the three-page Quantum CV on 23 December 2026 with the two-page limit suspended. On the first page, put circuit design, the CPU/GPU determinant project and technical roles in the left column. Put education, technical skills and languages in the right column. Place *Technical Training* across the full width below both columns. Omit the CPU/GPU benchmark paragraph. Cite the DAC paper in the circuit design entry. Use the following pages for appointments, research visits, recognition, teaching and a single bibliography. Place the extended preprint link with the proceedings reference. Group visits by host and list thematic programmes separately. Omit the March 2023 visit to KU Leuven from this CV.

## Shared format and evidence

Use the [standard academic template](../../tmpl/Cv-Academic_tmpl.tex) and its generated source `gen/Cv-Academic.tex`. Preserve the two-column opening, contact area, ruled headings and the `\block`, `\voice` and `\skill` conventions. The dossier and the generator's separate industry format remain available for other uses.

Keep names, contact details, degrees, employers, dates and languages consistent across tracks. Change the profile, project order and selection of technical evidence by track. Describe what the candidate did, how it was assessed and where the reader can inspect it. Date older training and distinguish it from recent practice. A publication and its longer preprint count as one contribution.

Use the [shared data](../../data/README.md), [author confirmations](../confirmed-data.md) and original project reports. Record the sources for new claims in the track's [review notes](../ai-tailored/README.md). Leave out private information, speculative proficiency levels and unsupported job titles.

## When a vacancy arrives

1. **Select by duties.** For example, a quantum software posting centred on GPU simulation may fit Scientific Computing / HPC better than Quantum. Check the required language, length, format and disclosure rules.
2. **Check the base.** Compare dates, links and claims with current records. If the track is still a draft, keep its review status visible. If a fact has changed, update the affected bases together after the relevant approval.
3. **Reuse by default.** Keep employer names and vacancy-specific motivation in the application form or cover letter. When a real constraint calls for a variant, change the smallest useful passage, reorder a project or translate the approved text. Preserve the base and review only the differences.
4. **Build and review changes.** Follow the [repository checks](../../AGENTS.md#tailoring-a-cv-for-a-position) and [standalone build guide](../build.md#standalone-documents). Check the rendered pages, the extracted text, dates, links, citations and authors. Record the reason for the change and the approval state.

## Files and maintenance

Keep one editable base per track directly in [ai-tailored](../../ai-tailored/README.md). Use `YYYY-Cv-Base-NA-Sector[-Draft].tex` with `Quantum`, `HPC`, `Ai` or `IT`. Follow the [filename convention](../../AGENTS.md#ai-document-filenames-and-versions) for variants and notes. Remove `-Draft` only after author approval. Update links here and in the source index. Keep local PDFs in `build/ai-tailored/` and preserve historical records.

The four tracks are standalone editorial selections. The standard build refreshes the underlying data and layouts. It does not overwrite these CVs. Revisit a base when evidence, factual details or the target work changes.
