# Channel Lab

[Launch Channel Lab](https://billmcdavitt.github.io/channel-lab/) to analyze stream cross sections and stage-discharge relationships. Files are processed locally in your browser.

## Data inputs

Select feet or meters before importing. Choose Open file for CSV, TXT or SEC, or paste into Edit survey. A saved JSON project restores settings too.

Survey — station, elevation in the same units. Enter 2–5,000 points across the channel in increasing station order. A single header is optional. Use Allow undercut banks for local reversals.

Check column numbers and choose Apply survey. Enter water surface slope as a ratio, stage limits in the survey elevation datum and a positive stage increment. Supply Manning’s n or the inputs shown for your resistance method.

Survey points example

```csv
station,elevation
0,106.6
12,105
30,100
48,104
65,106.6
```

## Downloads

Select CSV or Excel (.xlsx) beside Download results for the hydraulic results at every stage, including extrapolation flags. Save project keeps editable inputs in JSON.

## Attribution

U.S. Forest Service staff contributed to the original WinXSPro software. Channel Lab is an independent browser adaptation of WinXSPro, the Forest Service cross-section analysis tool. It has no agency endorsement. Verify results independently before engineering use.

[Original WinXSPro software and Forest Service tools](https://www.fs.usda.gov/biology/nsaec/products-tools.html)
