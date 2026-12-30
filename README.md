---
license: cc-by-4.0
language:
- en
- nl
pretty_name: Dutch Neighbourhood Index 2026
tags:
- netherlands
- geospatial
- liveability
- real-estate
- open-data
- urban-planning
size_categories:
- 1K<n<10K
configs:
- config_name: municipalities
  data_files: data/municipalities.csv
- config_name: pc4
  data_files: data/pc4_life_score.csv
---

# Dutch Neighbourhood Index 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25799082.svg)](https://doi.org/10.5281/zenodo.25799082)

Liveability scores for **326 Dutch municipalities** and **3,638 four-digit postcode areas (PC4)**, built from **456,151 scored six-character postcodes (PC6)** using open data, including CBS and Leefbaarometer, combined with the CasaCanal scoring model.

Made by [CasaCanal](https://casacanal.nl), an independent platform that helps people choose where to live in the Netherlands. Browse the data by city, neighbourhood and postcode at **[casacanal.nl/netherlands/best-places-to-live](https://casacanal.nl/netherlands/best-places-to-live)**.

## Files

| File | Rows | What it contains |
|---|---|---|
| `data/municipalities.csv` | 326 | Every municipality with at least 300 scored PC6 postcodes: Life Score, national percentile, safety, six dimension scores and two lifestyle profiles |
| `data/pc4_life_score.csv` | 3,638 | Every PC4 area with at least 10 scored PC6 postcodes: Life Score and national percentile |

### Columns

**municipalities.csv**

| Column | Meaning |
|---|---|
| `rank` | Rank by Life Score (1 = highest) |
| `municipality` | CBS municipality name (e.g. `'s-Gravenhage` = The Hague) |
| `pc6_count` | Number of scored six-character postcodes in the municipality |
| `life_score` | Life Score, 0–100 scale (50 = baseline, 100 = needs fully met). Mean of the municipality's PC6 scores |
| `life_pct_nl` | Share of Dutch PC6 postcodes with a lower Life Score (%) |
| `safety_score`, `safety_pct_nl` | Leefbaarometer 2024 nuisance and safety component, and its national percentile. **Not** police crime statistics |
| `education_score`, `transportation_score`, `green_score`, `health_score`, `social_life_score`, `investment_score` | The six dimensions behind the Life Score |
| `family_score`, `budget_score` | Lifestyle profiles: the same data re-weighted for families and for buyers on a budget |

**pc4_life_score.csv**

| Column | Meaning |
|---|---|
| `pc4` | Four-digit postcode area |
| `municipality` | Municipality most of its postcodes belong to |
| `pc6_count` | Number of scored six-character postcodes |
| `life_score`, `life_pct_nl` | As above |

## Method

- Every residential six-character postcode is scored on six dimensions (education, green space, health care, investment potential, social life, transportation) from CBS, BAG, Leefbaarometer, RIVM and DUO data. Full method: [casacanal.nl/methodology](https://casacanal.nl/methodology).
- **Life Score** = 0.6 × urban score + 0.4 × nature score (CasaCanal model V7.0, V56.4 weights).
- An area's score is the **mean of its PC6 scores**. National percentiles compare that mean with all scored Dutch PC6 postcodes.
- Scores describe the **living environment** of an area. They are not a valuation of individual homes and not a crime rate.

## Sources

CBS (PC6 statistics 2024, proximity to amenities, WOZ values), BAG 2026 (Kadaster), Leefbaarometer 2024 (Ministry of BZK), RIVM (noise, greenery), DUO (school results). Source list and dates: [casacanal.nl/data-sources](https://casacanal.nl/data-sources).

## Licence and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt the data, including commercially, as long as you credit CasaCanal with a link:

> CasaCanal Dutch Neighbourhood Index 2026, https://casacanal.nl

With DOI: CasaCanal (2026). *Dutch Neighbourhood Index 2026* (v2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25799082

## Mirrors

[Kaggle](https://www.kaggle.com/datasets/casacanal/dutch-neighbourhood-index-2026) · [Hugging Face](https://huggingface.co/datasets/Casacanal/dutch-neighbourhood-index) · [GitHub](https://github.com/casacanal/dutch-neighbourhood-index) · [Zenodo](https://doi.org/10.5281/zenodo.25799082)

## More detail

Street-level (PC6) scores, lifestyle weighting and neighbourhood pages are at [casacanal.nl](https://casacanal.nl). Postcode-level data files for businesses: [casacanal.nl/data](https://casacanal.nl/data).

Version: 2026-12 · Model V7.0
