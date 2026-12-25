# Development ideas — Smith Chart Clock

← [Wiki home](../README.md)

These are design ideas that the code shows. They are not a plan. Roadmap items live only in the monorepo `roadmap.htm`.

- **The chart as a correlator.** Any two wheels can be added as phasors (`PLOT_PAIRS`). The day path then shows when two periods agree or cancel.
- **Normalization as the common idea.** A day, an hour and a minute are each 1, so each reading is already a |Γ| (`smith_chart_clock.html`, Normalized Time card).
- **Fields as modulators.** A time field can set an angle, or a length of an arm, corner or side. The clock becomes a small synthesiser of figures.
- **Zoom reveals the printed chart.** Past a zoom level, values are written on the curves themselves, as the axis and rim leave the view (`js/render-chart.js`).
- **A printed chart below the dial.** The radial parameter strip copies the rulers of a paper Smith chart, with one live cursor per half (`js/render-loci.js`).
- **History presets.** The presets jump to dates such as "Smith 1939" and a 1944 radar date (`applyPreset`, `js/canvas-view.js:209`).
- **One implementation.** The page is the clock. A port that nothing runs goes to history.
