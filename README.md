# Cybersecurity Capacity Paradox

A compact data analysis project exploring a counterintuitive question: do countries with stronger cybersecurity capacity experience fewer cyber incidents, or do they record more incidents because they are larger, more digitalized, and better at detecting and reporting attacks?

The project focuses on the **Cybersecurity Capacity Paradox**: higher-capacity countries may appear more exposed in incident datasets not because their defenses are weaker, but because their digital footprint, target value, detection capability, and public reporting are greater.

## Project Overview

This repository combines country-year data on:

- recorded cyber incidents
- Global Cybersecurity Index (GCI) tiers
- military expenditure from SIPRI
- political violence events

The main analysis covers **2016-2025** and compares cybersecurity capacity with recorded cyber-event counts, motive composition, military spending, and political violence indicators.

> Important: in the GCI tier scale used here, **T1 is the strongest cybersecurity tier** and **T5 is the weakest**.

## Repository Structure

```text
.
+-- Clean start/
|   +-- cyber_events_2026-05-19_filled_reliable.csv
|   +-- gci_rank_2016_2025_f.xlsx
|   +-- number_of_political_violence_events_f.xlsx
|   +-- SIPRI-Milex-2014-2025_normalized.csv
|   +-- SIPRI-Milex-2014-2025_normalized.xlsx
+-- CSI raw/
|   +-- Source PDF extracts for historical GCI data
+-- Cybersecurity_Capacity_Paradox/
    +-- Clean_project.ipynb
    +-- Clean_project_readable_v3.ipynb
    +-- Presentation/
        +-- PowerPoint presentation files
```

## Main Notebook

Use:

```text
Cybersecurity_Capacity_Paradox/Clean_project_readable_v3.ipynb
```

This is the clearest version of the analysis. It:

- loads and standardizes the source datasets
- builds a country-year panel
- tracks annual cyber-event, military-spending, and political-violence trends
- compares cyber incidents by GCI tier
- analyzes victim-country and actor-country motive composition
- runs exploratory correlation, lag, and Poisson regression checks
- ranks the most frequently attacked countries

## Key Finding

The analysis supports the idea that stronger cybersecurity capacity does not automatically mean fewer recorded cyber incidents. Countries in stronger GCI tiers often record more incidents, likely because they are larger digital targets and have better detection and disclosure practices.

This should be read as **exploratory evidence**, not as a causal claim. The annual sample is small, cyber incidents are highly concentrated across countries, and reporting quality varies.

## How To Run

1. Clone the repository.
2. Open `Cybersecurity_Capacity_Paradox/Clean_project_readable_v3.ipynb`.
3. Install the Python packages used in the notebook:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels openpyxl
```

4. Run the notebook from the repository root or from the `Cybersecurity_Capacity_Paradox/` folder.

The notebook automatically looks for the source data folder under common names such as `Clean start`, `Clean Start`, or `CleanStart`.

## Outputs

The repository includes presentation materials in:

```text
Cybersecurity_Capacity_Paradox/Presentation/
```

These slides summarize the main story and final interpretation of the cybersecurity capacity paradox.

## Notes

- The cyber-event dataset filename includes 2026, but the main comparative analysis is limited to 2016-2025.
- GCI tiers are interpreted as ordered capacity levels: `T1 = strongest`, `T5 = weakest`.
- Regression results are exploratory because the yearly panel has limited statistical power.
