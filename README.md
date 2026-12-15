# How Have the Causes of NYC Subway Delays Changed Since 2020?

Ain Siddiqui and Noah Apteker

A STAT 5702 (Exploratory Data Analysis and Visualization) final project that uses the MTA's own open data to show what causes New York City subway delays, how that has changed since 2020, and how one disruption can affect several lines at once.

The project has three main parts:

- **The website**, live at **[whythetrainislate.netlify.app](https://whythetrainislate.netlify.app/)**: an interactive subway station where each train opens its line's delay record, plus a dashboard of incidents by cause and by line and a link to the full report. Its files are in [`docs/`](docs/), and Netlify redeploys it whenever `main` changes.
- **The slides** ([`docs/slides.html`](docs/slides.html)), live at **[whythetrainislate.netlify.app/slides.html](https://whythetrainislate.netlify.app/slides.html)**: our interactive presentation. Advancing past the last slide returns to the website.
- **The report** ([`report/final-report.pdf`](report/final-report.pdf)): the full write-up of our research questions, methods, figures, findings and limitations.

The analysis code and every figure are in [`notebooks/EDAV_Subway_Analysis.ipynb`](notebooks/EDAV_Subway_Analysis.ipynb).

## Main findings

- **Totals held steady, but the causes changed.** Incidents stayed near 5,800 to 6,500 a month from 2022 to 2026, while operating-condition incidents fell 46%, planned track work rose 35%, and infrastructure and equipment incidents rose 18%.
- **Crew shortages were a one-year shock.** Crew availability made up 35% of incidents in 2021 and 7 to 10% from 2022 on.
- **Equipment and infrastructure problems keep growing,** from about 820 incidents a month in 2020 to about 1,480 in 2026 (18% to 25% of all incidents), even as overall incidents fell in 2025.
- **Lines that share track are disrupted together.** 42% of unplanned incidents in the MTA's service alerts affected more than one line, led by the 2/3, 4/5 and A/C pairs.

## Data

| Dataset | Source | In this repo |
|---|---|---|
| MTA Subway Delay-Causing Incidents: Beginning 2020 | [data.ny.gov/d/g937-7k7c](https://data.ny.gov/d/g937-7k7c) | `data/subway_incidents.csv` |
| MTA Service Alerts: Beginning April 2020 | [data.ny.gov/d/7kct-peq7](https://data.ny.gov/d/7kct-peq7) | `data/MTA_Service_Alerts_subway_snapshot.csv.gz`: subway alerts only, with the six columns we use (the full download is about 140 MB, over GitHub's file limit) |

Both are published by the Metropolitan Transportation Authority on the New York State Open Data portal. The incidents data runs from January 2020 to October 2026; the service alerts from April 2020 to August 2026.

## Repository layout

```
data/        incident counts and the subway service-alerts snapshot
docs/        the website (index.html, slides.html, data.json, build_data.py, final-report.pdf), published by Netlify
notebooks/   analysis notebook with every figure
report/      project proposal and final report
```

## The notebook

`notebooks/EDAV_Subway_Analysis.ipynb` builds every figure in the report. It looks for both datasets in a `data/` folder next to where it runs, checks them against stored checksums, and downloads any that are missing from this repository, so it runs in Colab or locally without setup.

## Reproducing the website data

`docs/build_data.py` rebuilds `docs/data.json` from the two datasets:

```bash
python3 docs/build_data.py data/subway_incidents.csv data/MTA_Service_Alerts_subway_snapshot.csv.gz
```

It needs Python 3 with pandas. To view the site locally, serve the folder rather than opening the file directly, because the page loads `data.json`:

```bash
python3 -m http.server 8000 --directory docs
```

Then open http://localhost:8000.

## Limitations

- The incidents data counts delay-causing incidents, not how long delays lasted or how many riders were affected.
- Counts are not adjusted for how much service each line runs, so long, busy lines naturally record more incidents.
- 2020 and 2021 were shaped by the pandemic, and the MTA changed its delay methodology in 2024.
- The MTA reports the J and Z together and counts the W with the N.
- Service alerts show which lines were affected by the same incident, not that a delay on one line caused delays on another.

## AI assistance

We used an AI assistant to help write code for our charts and build the website. We chose the research questions and visuals, checked the outputs against the data, and wrote the interpretations.
