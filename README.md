# Postoperative PE and major bleeding dashboard

Interactive national trends accompanying the manuscript "Pulmonary embolism and major bleeding after primary elective hip and knee replacement in England, 2006 to 2025: population based retrospective cohort study".

- **Live dashboard:** https://billyzhonguom.github.io/postop-pe-dashboard/
- **Updated:** 13 December 2026
- **Admissions for the operation:** 1 January 2006 to 31 December 2025
- **Follow-up ends:** 30 April 2026
- **Cohorts:** 1,114,263 knee and 1,066,996 hip replacements
- **Analysis:** aggregate result release `20261211`

## Content

Annual figures by year of admission for the operation, 2006 to 2025:

- Pulmonary embolism and major bleeding: overall (the admission for the operation plus the 90 days after discharge), in hospital, and after discharge
- Metrics: standardised rate (age and sex) and crude rate per 100 procedures, rate per 100,000 adults in England, number of patients, and events after discharge as a percentage of overall events
- Number of procedures and median length of hospital stay

The study design, the definitions of the outcomes and the statistical methods are described in the manuscript; the page refers to it by its title. Estimates by calendar period, post-discharge time profiles, bleeding subtypes and baseline characteristics are reported in the manuscript and its supplement and are not shown here. Regional, ICB, Trust and provider benchmarking are outside this dashboard's scope.

## Maintenance

This is a deployment mirror. The page is built in the parent `postoperative-pe-bleeding` project from `dashboard/src/` by `dashboard/build_trends_dashboard.py`, which checks annual coverage and cohort sizes and stops if a count below 10 would be published. Copy the resulting `index.html` here and push to `main`; a GitHub Actions workflow then publishes it to GitHub Pages. Do not edit `index.html` in this repository.

The deployed page is one file. It loads Apache ECharts, jQuery and Select2 from public content delivery networks; all numbers are embedded from aggregate tables. No patient-level data are included. Opened inside a frame, or with `?embed=1` in the address, the page shows the tool without its title and note.

Applied Health Research Unit, Nuffield Department of Population Health, University of Oxford.
