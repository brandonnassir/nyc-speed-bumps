# The 2024 version

My entry for the qualifying round of the Alteryx SparkED Datathon in New York, March 2024. I keep it here so anyone can compare it with the new analysis.

| File | What it is |
|---|---|
| `report_2024.pdf` | The slides I submitted |
| `workflow_2024.yxmd` | The Alteryx workflow. I replaced the file paths from the computer I built it on |
| `charts_2024.ipynb` | The notebook that drew the charts |
| `accidents_before_and_after.csv`, `people_before_and_after.csv` | The workflow's results. In both, 2 means before and 1 means after |
| `maps/` | Screenshots from Alteryx (© Mapbox © OpenStreetMap) |

## What it got wrong

- **The 37% wasn't the speed bumps.** Reported crashes fell 39% across the whole city over the same dates. The [new notebook](../speed_bumps.ipynb) explains why.
- **Slide 4 has a typo.** It says people injured fell 39%. The results file says 6.5% (5,289 to 4,944). The 39% belongs to people killed.
