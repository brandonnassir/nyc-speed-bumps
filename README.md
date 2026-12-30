# Do speed bumps make New York City safer?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brandonnassir/nyc-speed-bumps/blob/main/speed_bumps.ipynb)

In 2024 I reported that crashes fell 37% near New York's new speed bumps. This project checks that claim in Python, with current city data. The speed bumps weren't the reason for that drop. They do seem to protect people on foot.

**[See the map and charts](https://brandonnassir.github.io/projects/nyc-speed-bumps.html)** on my portfolio, or read the [one-page summary](speed-bumps-summary.pdf).

![Pedestrians hurt or killed on blocks that got speed bumps, compared with blocks still waiting. The two match for three years before. After, fewer are hurt on the blocks that got them.](results/pedestrians.png)

## What I found

1. **Crashes fell about as much everywhere.** Over the same dates, reported crashes fell 39% across the whole city. In April 2020, crashes with only property damage stopped having to be reported to police.
2. **About 11% fewer pedestrians were hurt or killed** than expected, going by blocks still waiting for speed bumps. The likely range is 2% to 18%.
3. **Speed bumps take about six years to arrive.** For those built in 2011 to 2013, the typical wait was just over one. The city used to approve 28% of requests. Now it approves 8%.
4. **Most blocks are judged on speed, not harm.** Blocks turned down as too slow had more pedestrians hurt than blocks that were approved.

## Run it

Open [`speed_bumps.ipynb`](speed_bumps.ipynb) in Colab with the button above and choose *Runtime > Run all*. It downloads all the data and takes a few minutes. No account or key is needed for the data.

To run it on your own computer:

```
pip install -r requirements.txt jupyterlab
jupyter lab speed_bumps.ipynb
```

## How the test works

The city adds speed bumps a few blocks at a time. For each of 1,549 blocks that got them from mid-2015 to 2023, I counted people hurt within 100 feet for three years before and three years after. Then I compared the change with blocks in the same borough, over the same dates, that didn't get theirs until more than three years later.

The notebook repeats the test ten other ways, runs two checks that should find nothing, and shuffles the dates at random to see what chance would do.

## What it can't tell you

- Police reports miss some injuries, and about one crash in ten has no usable location.
- Speed bumps can arrive with other changes, such as new signs. I can't separate them.
- Chance alone gave a change this big about 4% of the time.
- The 11% is an average. It won't hold for every block.

## What's here

| | |
|---|---|
| [`speed_bumps.ipynb`](speed_bumps.ipynb) | The full analysis, with results already in it |
| [`speed-bumps-summary.pdf`](speed-bumps-summary.pdf) | The findings on one page |
| [`results/`](results) | What the notebook saves: charts, numbers, map data and the list of approved blocks still waiting |
| [`original_2024/`](original_2024) | My 2024 datathon entry, and what it got wrong |

## Where the data comes from

Crashes, speed bumps, requests and streets come from [NYC Open Data](https://opendata.cityofnewyork.us). Income and population come from the [Census Bureau](https://www.census.gov/programs-surveys/acs). The notebook links to each one.

Brandon Washington, December 2026
