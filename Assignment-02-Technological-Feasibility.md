# Assignment 02: Technological feasibility check

**Lecture / file:** "בדיקת היתכנות טכנולוגית"  ·  **Rubric:** 2.2 (and 2.7 risks)  ·  **Status:** Literature done; AI check open  ·  **Issues:** #8, #9, #10, #11

## Contents
1. [What the lecturer asked](#what-the-lecturer-asked)
2. [Our answer](#our-answer)
3. [Evidence per component](#evidence-per-component)
4. [AI use](#ai-use)
5. [Open items](#open-items)

## What the lecturer asked
- **(a)** Ask an AI (Perplexity, GPT) to judge the idea **only on technological feasibility, using only academic sources**, and compare the answers (the lecture's ice-filter example).
- **(b)** Check it yourself on **ScienceDirect** through the JCE library: Review + Research articles, 2024-2026, export each citation with "Export citation to text".
- Algorithm slides must **explain each technology**, not just list names.

## Our answer
**Conclusion: feasibility is high.** Every component relies on proven technology: push alerts and smartphone apps, discrete-event simulation of stroke pathways, and health-economic models of time to treatment. The novelty is in combining them, not in a technological breakthrough.

Main technological risks: (1) integration with hospital systems (EHR, PACS, on-call rosters); (2) alert fatigue if escalation is not smart; (3) regulatory classification; (4) existing patents on alert escalation (e.g. US 8,775,196).

## Evidence per component
| Component | Key evidence |
| --- | --- |
| Base: AI alerts work | Viz.ai meta-analysis, 12 studies, 15,595 patients: faster workflow, no significant outcome change [3]. Hub-and-spoke: CTA-to-notification 26 → 7 min [4] |
| Escalation engine | Urgent alerts wait: median 102 min to acknowledge by pager in a small ICU trial [11]. Alert override rates 46-96% (Poly 2020), so escalation must be smart |
| Dashboard | Measurement plus a quality program cut median door-to-needle 77 → 67 min [12] |
| Digital twin | Discrete-event simulation of a stroke centre: door-to-needle 39.4 → 23.0 min in the model [6] |
| ROI calculator | Each minute faster ≈ €309 health value and 1.3 disability-free days [8] |

Full findings: [research file, section 12](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/research/VizAI_Project_Research.md#12-technological-feasibility-assignment-research-found-2026-11-01) and the [ScienceDirect pack](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/research/ScienceDirect_Literature_2026-11-09.md) (15 papers, checked DOIs).

## AI use
Prompt for part (a), in #8:
> Below is a proposal. Examine it only on technological feasibility. Rely only on academic sources and cite them in full (authors, year, journal, DOI). Say explicitly when you cannot find a source. [paste the venture]

Screenshot it and log it in [Appendix C](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/appendix-c-ai-use.md).

## Open items
- [ ] Run part (a) in Perplexity **and** GPT, compare, open every cited source (#8)
- [ ] Regulation, IP and risks slide (#11)
