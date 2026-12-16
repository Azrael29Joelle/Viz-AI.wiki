# Business model and ROI calculator

**Rubric:** 3.7 business model and pricing; input to 4.1-4.6 financial plan  ·  **Status:** Drafted  ·  **Issues:** #13, feeds #22

- Full page with the source check: [business-model-and-roi.md](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/business/business-model-and-roi.md)
- Spreadsheet: [ROI_calculator.xlsx](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/business/ROI_calculator.xlsx). Change only the yellow cells in *Inputs*

## Contents
1. [Business model](#business-model)
2. [ROI base case](#roi-base-case)
3. [Scenarios](#scenarios)
4. [Revenue for the financial plan](#revenue-for-the-financial-plan)
5. [How to talk about the value](#how-to-talk-about-the-value)

## Business model
| | |
| --- | --- |
| Who pays | The hospital or its health-system group |
| Who uses it | On-call stroke doctors and nurses (app), stroke-unit and hospital managers (dashboard, simulation, ROI report) |
| What they buy | Yearly SaaS subscription per hospital + one-time setup (FHIR integration, training) |
| Draft price | €15,000 / year + €5,000 setup *(lowered from €40,000 + €15,000 on 16 Dec 2026, below the $25,000 worked example for Viz.ai itself [51]; still our assumption)* |
| Channel | Stroke centres first, then their spoke hospitals; later a partnership with Viz.ai |

## ROI base case
120 thrombectomy patients/year × 20% alerts unanswered × (30 min lost × 70% recovered) = **504 minutes saved/year** → × €309 [8] = **€155,736** health value + €5,283 from 2 extra thrombectomies [10] = **€161,019/year**.
ROI from year 2: **+973%** (about €10.7 per €1). **Break-even: about 49 minutes saved per year**, under half a minute per treated patient.

## Scenarios
| | Cautious | Base | Optimistic |
| --- | --- | --- | --- |
| Minutes saved / year | 90 | 504 | 1,530 |
| Value / year | €27,810 | €161,019 | €485,978 |
| ROI from year 2 | +85% | +973% | +3,140% |

## Revenue for the financial plan
| | Y1 | Y2 | Y3 | Y4 | Y5 |
| --- | --- | --- | --- | --- | --- |
| Paying hospitals | 0 | 1 | 3 | 6 | 10 |
| Revenue | – | €20,000 | €55,000 | €105,000 | €170,000 |

## How to talk about the value
- €309/minute is a **net monetary benefit** (QALYs at €80,000 each, 5 years, Netherlands). It is value of care, **not hospital profit**.
- Faster treatment barely changes costs [8], [9]. The cash argument is thrombectomy itself saving about £2,297 per patient over 5 years [10].
- Israeli cost and volume data are still missing.
