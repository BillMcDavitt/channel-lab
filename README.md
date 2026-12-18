# Single Cross-section analysis | The Channel Restorationist

**[Launch the Single cross section analyzer ](https://billmcdavitt.github.io/single-xs-analysis-web/)** · [Try the sample survey](#try-the-cedar-creek-survey) · [Bring your own data](#bring-your-own-data)

Channel Lab is an independent, browser-based adaptation of **WinXSPRO**, the stream channel cross-section analysis software developed with the U.S. Forest Service. Use a surveyed cross section to explore how water depth, width, velocity, and discharge change as the water rises. If you surveyed the same reach twice, you can also see where the bed scoured or filled.

## From WinXSPRO for Windows to Channel Lab

The U.S. Forest Service made [WinXSPRO](https://www.fs.usda.gov/biology/nsaec/products-tools.html) available as a downloadable Windows program. It helped practitioners turn field measurements into a picture of the channel and a set of hydraulic estimates across a range of water levels. In 2005, the Forest Service’s Rocky Mountain Research Station published the [Version 3.0 user’s manual](https://doi.org/10.2737/RMRS-GTR-147).

Channel Lab brings that workflow to the web. Open a survey, move the water surface up and down the profile, and watch the hydraulic estimates change. The profile, rating curves, and results table all use the same survey and settings. You can save the analysis for a return visit or take the results into a spreadsheet.

The application runs in a modern browser without a Windows installation. **Survey files are processed locally in your browser.** You can also download this repository and open `index.html` directly.

## Try the Cedar Creek survey

Channel Lab opens with **Cedar Creek · XS-01**. Choose **Restore sample** if you have already changed the settings.

1. Find **Water stage** under the cross-section profile. At the sample’s starting water-surface elevation of **103.5 ft**, the water spans **44.18 ft** and the estimated discharge is **384.72 ft³/s**.
2. Raise the stage and watch where the water reaches flatter ground along the banks. How much wider does the channel get for the next foot of rise?
3. Open **Rating curves** to see how discharge changes with stage. Switch to **Hydraulics** to inspect the calculated values at each of the 25 sample stages.
4. Change Manning’s roughness coefficient while holding stage and slope fixed. Notice which values change. The survey and water level determine the wetted area, while resistance affects the estimated velocity and discharge.

## Bring your own data

Choose **US customary (ft)** or **Metric (m)** before importing. Select **Open file** for a CSV, TXT, or SEC file, or paste points into **Edit survey**. The first column in this example is distance across the channel. The second is bed or bank elevation.

```csv
station,elevation
0,106.6
12,105
30,100
48,104
65,106.6
```

- **Survey geometry.** Use 2–5,000 points in the same length units, with an optional header. Enter stations in increasing order. Enable **Allow undercut banks** for local reversals. Check the station and elevation columns, then choose **Apply survey**.
- **Field corrections.** The survey editor also supports rod-and-level slope distances and sag-tape measurements. Choose the method that matches your field notes.
- **Stage range.** Enter low and high water-surface elevations in the survey’s vertical datum and a positive increment. A stage of 103.5 ft means an elevation of 103.5 ft on that datum, not 103.5 ft of water depth.
- **Slope and resistance.** Enter water-surface slope as a ratio. For example, a fall of 2 ft over 1,000 ft gives a slope of `0.002`. Choose Manning’s n, Jarrett, or Thorne & Zevenbergen and supply the requested inputs.

**Advanced settings** let you vary slope and roughness with stage, divide the cross section at up to four stations, and explore sediment transport estimates using Parker (1990), Parker (1982), or Ackers–White for sand.

## Compare repeat surveys

Load the **later** survey as the current profile. Select **Compare** and paste the **earlier** survey using strictly increasing stations. Check that the units, vertical datum, and station reference agree. Use the offsets only when you have a known correction to apply.

Channel Lab reports scour, fill, and net change over the shared station range. These are **cross-sectional areas** in square feet or square meters. Estimating a sediment volume requires additional information about how the change extends along the reach.

## Save and share your work

| To keep | Choose | File |
| --- | --- | --- |
| Editable survey and analysis settings | **Save project**, then **Open file** to resume | JSON |
| Applied cross-section points | **Edit survey → Save applied SEC** | SEC |
| Hydraulic results for every stage, including extrapolation flags | **Download results** | CSV or Excel (.xlsx) |

Check the **Extrapolated** column before using the results. Channel Lab flags stages above the lower of the two survey endpoint elevations. At those stages, the survey may end before the water’s edge. Consider extending the survey before relying on the estimated width or discharge.

## Attribution and engineering use

The U.S. Forest Service and its collaborators developed the original WinXSPRO software. **The Channel Restorationist** developed Channel Lab independently. The Forest Service has not endorsed this application. Check survey coverage, slope, roughness, and the assumptions of the selected method before using results for engineering decisions. Verify critical calculations independently.

**Reference** — Hardy, Thomas, Palavi Panja, and Dean Mathias. 2005. [*WinXSPRO, a channel cross section analyzer, user’s manual, version 3.0*](https://doi.org/10.2737/RMRS-GTR-147). General Technical Report RMRS-GTR-147. USDA Forest Service, Rocky Mountain Research Station.
