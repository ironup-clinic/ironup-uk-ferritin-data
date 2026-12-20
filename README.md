# UK Ferritin Reference Ranges, Home Tests, and Private Iron Infusion Pricing Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25460458.svg)](https://doi.org/10.5281/zenodo.25460458)

Open, date-verified public UK reference datasets compiled and maintained by **[IronUp Clinic](https://ironupclinic.co.uk)** (IronUp Ltd, Canary Wharf, London).

**Not medical advice.** This dataset is for educational, journalistic, and research reference only. It does not constitute personal medical advice, diagnosis, or treatment recommendations. Any clinical treatment, including an iron infusion, is only given if clinically appropriate after a consultation with a qualified clinician.

## What this dataset covers

1. **[`uk-nhs-lab-ferritin-ranges.csv`](./uk-nhs-lab-ferritin-ranges.csv)**
   Published adult female (and adult male comparison) serum ferritin reference intervals across 9 publicly accessible UK NHS hospital pathology handbooks (printed adult female lower limits ranging from 11 to 41 ug/L), compared against NICE Clinical Knowledge Summaries (CKS) and British Society of Gastroenterology (BSG 2021) iron deficiency guidance (<30 ug/L).
   Canonical guide: https://ironupclinic.co.uk/nhs-lab-ferritin-reference-ranges-uk

2. **[`uk-home-ferritin-tests.csv`](./uk-home-ferritin-tests.csv)**
   Publicly listed UK home finger-prick ferritin blood test kits (plus the free NHS GP venous blood test route), published prices in GBP, biomarkers included, whether C-reactive protein (CRP) is bundled, and laboratory/review notes.
   Canonical guide: https://ironupclinic.co.uk/home-ferritin-test-comparison-uk

3. **[`uk-private-iron-infusion-prices.csv`](./uk-private-iron-infusion-prices.csv)**
   Publicly listed UK private iron infusion clinic and hospital self-pay pricing (plus the eligible NHS hospital day-unit pathway), stated inclusions, and direct provider URLs.
   Canonical guide: https://ironupclinic.co.uk/iron-infusion-cost-uk

## How it was compiled and date range

- **Verification window:** 14 December 2026 to 20 December 2026 (`2026-12-14` for private iron infusion pricing; `2026-12-20` for NHS lab ferritin reference intervals and UK home ferritin test pricing).
- **Methodology:** Every figure was read directly from the relevant NHS Trust public pathology test directory or the UK provider's own public pricing page. No prices or reference limits were estimated or interpolated. Every single row contains a direct `source_url` and ISO-8601 `date_checked` timestamp.
- **Zero personal or patient data:** This repository contains only publicly published reference ranges and publicly listed pricing. It contains no patient records, no personal identifiers, no names, no contact details, and no clinical notes.

## Clinical guideline sources

- **NICE Clinical Knowledge Summaries (CKS): Anaemia - iron deficiency** (ferritin <30 ug/L clinical iron deficiency threshold): https://cks.nice.org.uk/topics/anaemia-iron-deficiency/
- **British Society of Gastroenterology (BSG) guidelines for the management of iron deficiency anaemia in adults (Snook et al., Gut 2021)**: https://gut.bmj.com/content/70/11/2030
- **NHS: Blood tests**: https://www.nhs.uk/tests-and-treatments/blood-tests/
- **NHS: Iron deficiency anaemia**: https://www.nhs.uk/conditions/iron-deficiency-anaemia/
- Individual NHS Trust pathology handbooks and private provider pricing URLs are cited row by row in the `source_url` column of each CSV file.

## Column dictionary

### `uk-nhs-lab-ferritin-ranges.csv`

| Column | Type | Description |
| --- | --- | --- |
| `nhs_trust_or_lab` | string | Name of the UK NHS Trust or NHS pathology network |
| `region` | string | UK region served by the Trust or laboratory |
| `adult_female_lower_ug_l` | number | Published adult female serum ferritin lower reference limit (ug/L) |
| `adult_female_upper_ug_l` | number | Published adult female serum ferritin upper reference limit (ug/L) |
| `adult_female_age_note` | string | Age band or menopause stratification noted by the lab |
| `adult_male_range_ug_l` | string | Published adult male serum ferritin reference range (ug/L) for comparison |
| `nice_bsg_deficiency_cutoff_ug_l` | number | NICE CKS / BSG 2021 clinical iron deficiency threshold (30 ug/L) |
| `lab_notes` | string | Direct interpretive notes from the lab handbook (e.g. CRP/inflammation) |
| `source_url` | URL | Direct public URL to the NHS Trust pathology test entry |
| `date_checked` | date (YYYY-MM-DD) | Date the public source page was checked |

### `uk-home-ferritin-tests.csv`

| Column | Type | Description |
| --- | --- | --- |
| `provider` | string | UK provider name or NHS GP pathway |
| `test_name` | string | Published test kit or pathway name |
| `published_price_gbp` | number | Publicly listed price in GBP (0 for NHS GP) |
| `pricing_note` | string | Promotional period, standard price note, or venous draw extras |
| `sample_type` | string | Capillary finger-prick kit, walk-in clinic, or venous draw |
| `includes_crp` | string | Whether C-reactive protein (CRP) is included in the panel |
| `biomarkers_included` | string | Biomarkers listed on the provider page |
| `lab_and_review_notes` | string | Published accreditation and doctor-review details |
| `source_url` | URL | Direct public URL to the provider's product or NHS page |
| `date_checked` | date (YYYY-MM-DD) | Date the public source page was checked |

### `uk-private-iron-infusion-prices.csv`

| Column | Type | Description |
| --- | --- | --- |
| `provider` | string | UK clinic, hospital, or NHS day-unit pathway |
| `location` | string | UK city or coverage area |
| `published_price_gbp` | number | Publicly listed baseline or package price in GBP (0 for eligible NHS) |
| `price_type` | string | Whether the listed price is an all-in package, typical total, or base fee |
| `inclusions_and_extras` | string | Stated inclusions (consultation, blood tests, observation, follow-up) and listed extras |
| `source_url` | URL | Direct public URL to the provider's pricing page or NHS guidance |
| `date_checked` | date (YYYY-MM-DD) | Date the public source page was checked |

## Known limitations

- **Sample coverage:** `uk-nhs-lab-ferritin-ranges.csv` covers 9 UK NHS hospital pathology networks whose ferritin handbooks were publicly accessible online without an NHS intranet login on 20 December 2026. It is not an exhaustive census of all UK NHS Trusts.
- **Assay variation:** Different laboratories use different immunoassay analysers (such as Abbott, Beckman Coulter, Roche, or Siemens), which contributes to differences in printed reference intervals.
- **Inflammation confounding:** Ferritin is an acute-phase reactant and can appear normal or elevated during infection or inflammation (elevated CRP) even when iron stores are depleted. Reference limits should always be interpreted alongside symptoms, full blood count, and inflammatory markers by a clinician.
- **Pricing changes:** Private blood test and clinic prices, promotional offers, and package inclusions change over time. Always confirm current pricing directly via each provider's `source_url`.
- **Clinic availability:** IronUp's Canary Wharf clinic is scheduled to open in early 2027 (register-interest stage as of December 2026); the home ferritin test is available online.

## How to cite

If you reference or reuse this dataset, please cite it using the Zenodo DOI below (also provided in [`CITATION.cff`](./CITATION.cff)):

- **All versions (always resolves to latest):** https://doi.org/10.5281/zenodo.25460458
- **Version `v2026.12` (December 2026):** https://doi.org/10.5281/zenodo.25460459
- **Zenodo record:** https://zenodo.org/records/25460459

Suggested plain-text citation:

> IronUp Ltd (2026). *UK NHS Lab Ferritin Reference Ranges, Home Ferritin Blood Tests, and Private Iron Infusion Pricing Dataset* (Version 2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25460459

## Licence

Released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** licence. See [`LICENSE`](./LICENSE) for full terms. You are free to share, cite, and adapt this dataset with attribution to IronUp Ltd (https://ironupclinic.co.uk).
