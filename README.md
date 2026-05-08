# UK Mortality Trends — Age × Sex × Cause × Deprivation

Interactive dashboard exploring UK mortality trends with a focus on the post-2011 life expectancy stall, the deprivation gradient, and post-pandemic excess mortality.

**Live dashboard:** open `index.html` in any modern browser, or enable GitHub Pages in repo settings to serve at `https://amcunningham.github.io/life-expectancy/`.

## What's in it

Five integrated views, all built from data extracted directly from named ONS / OHID publications. No synthetic, interpolated, or "illustrative" values.

1. **UK life expectancy at birth, 1980–2024** — every annual value from ONS single-year life tables. The 2011 stall and 2020 pandemic dip are annotated.
2. **England & Wales age-standardised mortality rate, 1994–2024** — from ONS Deaths Registered reference tables.
3. **Life expectancy by IMD decile, England 2011–13 to 2022–24** — most vs least deprived, plus the widening gap, from ONS HLE-IMD time series.
4. **Leading causes of death by age and sex, England 2015–2024** — from ONS Deaths Registered Table 4. Shows top causes per age band, including the rise of accidental poisoning to become the leading cause in 35–49y men, the post-2019 reversal of IHD trends in 50–64y, and rising liver disease across working age.
5. **Cause × deprivation × time, under-75 ASMR England 2016–2025** — from OHID Fingertips Mortality Profile, fetched via the Fingertips API. All-cause, cardiovascular, cancer, liver disease, respiratory — each shown for most deprived, mid, and least deprived deciles.

## Data sources

All data extracted programmatically from public ONS / OHID datasets. Specific files used:

- ONS — [Single-year life tables, UK 1980–2024](https://www.ons.gov.uk/peoplepopulationandcommunity/birthsdeathsandmarriages/lifeexpectancies/datasets/singleyearlifetablesukandconstituentcountries) (`nltuk198020241.xlsx`, published 10 Dec 2025)
- ONS — [Deaths registered E&W reference tables 2024](https://www.ons.gov.uk/peoplepopulationandcommunity/birthsdeathsandmarriages/deaths/datasets/deathsregisteredinenglandandwalesseriesdrreferencetables) (`annualdeaths2024.xlsx`, Tables 1 & 4)
- ONS — [Healthy Life Expectancy by IMD decile, England](https://www.ons.gov.uk/peoplepopulationandcommunity/healthandsocialcare/healthinequalities/datasets/healthylifeexpectancybynationalareadeprivationenglandtimeseries) (`hleimd2224eng.xlsx`)
- OHID — [Fingertips Mortality Profile](https://fingertips.phe.org.uk/profile/mortality-profile) (indicators 108, 40401, 40501, 40601, 40701; category type 115, IMD2019 & IMD2025 deciles)

## Methodology notes

- **Deprivation deciles** are England-wide LSOA-level IMD deciles. The dashboard uses IMD2019 deciles for 2016–2021 and IMD2025 for 2022–2025 (these are broadly compatible). Pre-2016 IMD2010 data is excluded to avoid spurious discontinuities — decile membership shifted enough between IMD editions to create misleading 30+ point jumps.
- **Leading causes** in the Deaths Registered tables are restricted to the top 5 per age × sex × year. Where a line appears to "drop out" of a chart, that cause has fallen below 5th place that year, not gone missing.
- **Under-75 ASMR** is the standard PHE definition for premature mortality.

## Tech

Single-file HTML. Uses Chart.js 4.4 and chartjs-plugin-annotation from CDN. All data inlined as JSON. No build step, no dependencies.

## Licence

Built on data published under the [UK Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Code is released under the same terms.
