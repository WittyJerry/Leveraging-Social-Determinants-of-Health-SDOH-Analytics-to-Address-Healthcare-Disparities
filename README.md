# HealthLink Analytics: Healthcare Equity and Social Determinants in The Gambia

A healthcare equity analysis for HealthLink Analytics, integrating demographic, geographic, social, and health data for 5,000 individuals across seven supplied area labels in The Gambia. The project focuses on admission and preventive-care patterns, with careful limits on what descriptive data can and cannot prove.

## Business problem

HealthLink needed a joined, trustworthy view of hospital admissions and preventive-care use alongside social determinants such as housing stability, literacy, and transport access, so equity discussions could start from consistent denominators rather than fragmented extracts.

## Data and grain

- **Individuals:** 5,000
- **Area labels:** seven supplied labels
- **Observation period:** unspecified in the source data
- **Sources:** four datasets joined one-to-one at individual level

After cleaning duplicates and an embedded header row and normalizing labels, the four sources joined one-to-one with no unmatched IDs.

## Tools

- **Power BI:** equity dashboards with area and determinant breakdowns
- **Power Query:** source cleaning, label normalization, and join preparation
- **DAX:** admission, preventive-use, and multiple-admission measures
- **Power Automate:** refresh and alert workflow design
- **Excel:** analysis workbook and reconciliation checks

## Method and definitions

- Cleaned and normalized each source before joining, then verified one-to-one matching with no unmatched IDs.
- Defined admission rate, preventive use, and multiple admissions as shares of the 5,000 individuals.
- Built disadvantage proxies for nonstable housing, low literacy, and poor transport access.
- Ran exploratory chi-square tests across 12 factors and two outcomes, with Holm adjustment for multiple comparisons.
- Kept the dashboard to aggregated counts only, with no person-level identifiers.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Individuals | 5,000 | Joined records |
| Admission rate | 3,139 / 5,000 = 62.78% | Individuals admitted |
| Preventive use | 85.88% | Individuals using preventive care |
| Multiple admissions | 26.48% | Individuals with repeat admissions |
| Nonstable housing proxy | 40.78% | Share of individuals |
| Low literacy | 40.68% | Share of individuals |
| Poor transport access | 34.04% | Share of individuals |
| Highest area admission rate | Basse, 65.84% | Within-area share |
| Lowest area preventive use | Kerewan, 82.61% | Within-area share |
| Preventive use, poor transport | 85.96% | Versus 86.47% with good transport |

- Admission and preventive-use patterns vary by area, with Basse highest on admissions at 65.84% and Kerewan lowest on preventive use at 82.61%.
- Preventive use is similar for poor transport, 85.96%, and good transport, 86.47%, so transport access should not be assumed to drive preventive use in this data.
- Preventive use rises modestly with education, from 84.39% with no education to 87.39% with secondary education, a descriptive difference only.
- Exploratory chi-square tests found no unadjusted p-value below 0.05 across 12 factors and two outcomes, and Holm-adjusted values were all 1.00. The data does not support determinant-level causal claims.

## Dashboard

![HealthLink dashboard view 1, healthcare overview](HealthLink_View_1_Updated.png)

![HealthLink dashboard view 2, social factors and service use](HealthLink_View_2_Updated.png)

The Power BI dashboards present admission, preventive-use, and determinant patterns by area using aggregated counts only. The area map is a labelled schematic, not validated GIS.

## Recommendations

1. Confirm the observation period, area definitions, and disease-label semantics with data owners before any external reporting.
2. Prioritize Basse admission review and Kerewan preventive-use outreach as descriptive starting points, paired with local service context.
3. Collect the missing area coverage and stronger determinant measures before testing equity interventions.
4. Keep reporting aggregated, with small-group suppression, given the sensitivity of health data.

## Limitations and what was not claimed

- Descriptive only: no causal claims and no population-prevalence claims.
- Disease labels describe category mix in the data, not clinical prevalence.
- Seven labels match seven of eight official local government areas; the missing area, Kuntaur, is absent, not zero.
- Observation period is unspecified, so rates are not annual or seasonal.
- The map is schematic and must not be read as validated geography.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| Admission rate | Individuals admitted, divided by all 5,000 individuals |
| Preventive use | Individuals recorded as using preventive care, divided by all individuals |
| Multiple admissions | Individuals with more than one admission, divided by all individuals |
| Disadvantage proxies | Nonstable housing, low literacy, and poor transport indicators |
| Area label | Supplied geography label; seven labels, one official area missing |

## Data-quality checks

- Duplicate and embedded-header removal in each source before joining.
- Label normalization, for example variant gender labels standardized to Female.
- One-to-one join verification across four sources with no unmatched IDs.
- Denominator checks for every rate at overall and area level.
- Multiple-comparison adjustment using the Holm method across exploratory tests.

## Deliverables

- Power BI equity dashboards using aggregated counts only.
- Power Query cleaning and join logic with DAX measures.
- Power Automate refresh and alert workflow design.
- Excel analysis workbook, data dictionary, and business insights report.

## How to read these results

Read area and determinant differences as descriptive patterns that need local context and better coverage before intervention design. The absence of significant associations after correction is itself a finding: it prevents overstated determinant claims on this data.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
