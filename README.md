# Citi Bike – Visualizations for Network and Spatial Data

CS5805 Information Visualization coursework. The notebook takes the Citi Bike trip data and answers the
assignment questions (1a–1l) with network and map visualizations: station networks, flow maps, an adjacency
matrix, treemap / sunburst / icicle charts, choropleths, symbol maps, cartograms and dot density maps.

The data turned out to be the **Jersey City** part of Citi Bike, so the "boroughs" in the questions are the
6 Jersey City wards (A–F), plus Manhattan and Brooklyn for the few trips that cross the river.

## What you need

- Python 3.10 or newer (built and tested with 3.12)
- Google Chrome – only used in the background to save the plotly charts (1e, 1f, 1g) as PNG
- An internet connection – the maps download a grey street basemap, and the ward / borough boundaries are
  downloaded the first time (after that they are read from `data/boundaries/`)

## Setup (one time)

Open a terminal in this folder and run:

```bash
python -m venv .venv

# activate it
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux

pip install -r requirements.txt
```

**Windows note:** if `pip install` fails with a "No such file or directory" error for a very long file path,
the project folder path is too long for Windows. Create the environment somewhere short instead and use it the
same way:

```bash
python -m venv C:\venvs\citibike-network
C:\venvs\citibike-network\Scripts\activate
pip install -r requirements.txt
```

## Run the notebook

1. Make sure the data file is at `data/raw/raw_data.csv`.
2. Open `notebook.ipynb` in VS Code (or Jupyter) and select the environment you created as the kernel.
3. Run all cells from top to bottom. A full run takes a few minutes, mostly for loading the data and
   downloading map tiles.

Each question has one cell. It prints the data used for the chart step by step (so you can check the
numbers), draws the chart, saves it to `outputs/`, and prints the Task 2 answers (a–d) underneath.

To run everything without opening an editor:

```bash
jupyter nbconvert --to notebook --execute --inplace notebook.ipynb
```

## Folder structure

```
Visualization for Network Data - Analyzing New York Citi data/
├── data/
│   ├── raw/
│   │   └── raw_data.csv                    # Citi Bike trip data (input)
│   └── boundaries/                         # created by the notebook on the first run
│       ├── jc_wards.geojson                # Jersey City ward boundaries (Jersey City open data)
│       └── nyc_boroughs.geojson            # Manhattan + Brooklyn boundaries (geodatasets)
├── outputs/                                # every chart, saved as PNG by the notebook
│   ├── 1a_station_network.png
│   ├── 1b_region_flows.png
│   ├── ...
│   └── 1l_dot_density.png
├── notebook.ipynb                          # all the code: preprocessing + one cell per question
├── Network and Spatial Data - Assignment.pdf   # the assignment brief
├── requirements.txt                        # Python packages
└── README.md
```

## Notes

- **Cleaning:** the raw file has every month appended twice, so exact duplicates are removed first
  (735,502 rows → 339,470 trips). Trips that end before they start, or that last longer than 24 hours, are
  removed too.
- **Definitions used:** a *near round trip* ends at a different station at most 500 m away. *Peak* means
  weekdays 07:00–10:00 and 16:00–19:00; every other hour is *off-peak*.
- **Basemap:** the grey street map comes from Esri World Gray Canvas. The credit line is hidden on the charts,
  so credit it in the report instead: "Basemap: Esri World Gray Canvas (© Esri, DeLorme, NAVTEQ)".
