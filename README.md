# Norman Roadway Application

OU MIS Case Competition: ranking road segments in each of Norman, Oklahoma's eight city council wards by congestion (volume-to-capacity ratio) and safety (collisions), then combining the two into one priority rank.

**Live app:** [ADD YOUR NETLIFY LINK HERE]

## What's in this repo

| Folder | File | What it does |
|---|---|---|
| `app/` | `index.html` | The full web app: map, rankings, data cleaning and segment editor. Open it in Chrome or Edge; it runs entirely in the browser. |
| `notebooks/` | `Ward8_Case_Competition.ipynb` | Ward 8 analysis: V/C ratios, collision totals and rankings for the team's 29 verified segments. |
| `notebooks/` | `Data_Cleaning.ipynb` | Cleans the raw ACOG traffic counts and the Norman collision workbook. |
| `notebooks/` | `Norman_All_Wards_Build.ipynb` | Builds 1–2 mile segments for Wards 1–7 from City of Norman GIS street centerlines and ranks all eight wards. |
| `results/` | `Norman_All_Wards_VC_Results.xlsx` | Final V/C, collision and priority rankings for all eight wards. |
| `docs/` | `Norman_Roadway_Application_Guide.pdf` | How-to guide for the app. |
| `docs/` | `Norman_Source_Code.docx` | All notebook code, cell by cell. |

## Results at a glance

167 segments analyzed across all eight wards: 138 GIS segments in Wards 1–7 plus Ward 8's 29 team-verified segments.

| Ward | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Segments analyzed | 12 | 10 | 23 | 24 | 32 | 28 | 9 | 29 |

## Method

- **Traffic:** highest valid ACOG daily count (FY19–FY26) on the same road within 100 m of the segment.
- **Capacity:** ACOG LOS E daily capacity by lane count (2 lanes 17,100; 4 lanes 34,200; 5 lanes 36,000; 6 lanes 52,300).
- **V/C ratio:** traffic ÷ capacity.
- **Collisions:** Norman crash records 2016–2025, one row per crash, matched to the same road within 100 m.
- **Ranking:** within each ward, segments with a V/C and at least one collision. Combined score = V/C rank + collision rank; priority 1 = lowest combined score.

## Running the notebooks

1. Open a notebook in [Google Colab](https://colab.research.google.com) (File → Upload notebook).
2. Run the first cell and upload the data files when asked: ACOG FY19, FY21, FY23, FY25, FY26 and `Traffic_Project_OU_FALL_PROJECT.xlsx`.
3. Run the remaining cells top to bottom. Each notebook saves its outputs as Excel files.

Data sources: ACOG traffic counts, ODOT AADT, City of Norman GIS and crash records. The raw data files are not included in this repo.
