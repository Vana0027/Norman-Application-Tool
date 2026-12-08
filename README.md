# Norman Roadway Application

OU MIS Case Competition: a web app that ranks road segments in each of Norman, Oklahoma's eight city council wards by congestion (volume-to-capacity ratio) and safety (collisions), then combines the two into one priority rank.

**Live app:** https://visionary-croquembouche-ed0d2e.netlify.app

## Source code

The whole app is one file, `index.html`: the page, the styling and all the JavaScript. It runs entirely in the browser with no server, install or account, and files loaded into it never leave the user's computer.

What it does:

- **Data cleaning:** reads the original ACOG traffic and Norman collision workbooks, cleans them in the browser and shows what was kept and set aside.
- **Analysis:** V/C, collision and combined priority rankings for every ward, exportable to CSV.
- **Map:** every segment drawn on the City of Norman street network, colored by V/C, traffic, collisions or lanes.
- **Editor:** correct a segment's lanes, traffic, capacity or collisions and every rank in that ward recalculates.

To run it on your own computer, download `index.html` and open it in Chrome or Edge.

## Method

- **Traffic:** highest valid ACOG daily count (FY19–FY26) on the same road within 100 m of the segment.
- **Capacity:** ACOG LOS E daily capacity by lane count (2 lanes 17,100; 4 lanes 34,200; 5 lanes 36,000; 6 lanes 52,300).
- **V/C ratio:** traffic ÷ capacity.
- **Collisions:** Norman crash records 2016–2025, one row per crash, matched to the same road within 100 m.
- **Ranking:** within each ward, segments with a V/C and at least one collision. Combined score = V/C rank + collision rank; priority 1 = lowest combined score.

167 segments are analyzed across all eight wards.

Data sources: ACOG traffic counts, ODOT AADT, City of Norman GIS and crash records.
