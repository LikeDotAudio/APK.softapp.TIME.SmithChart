# Manual — Smith Chart Clock

← [Wiki home](../README.md)

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The Smith Chart Clock shows the time on an RF impedance chart. Each time field turns one wheel. The page reads SWR, return loss and reflection coefficient from those wheels.

![Smith Chart Clock in LIVE mode, chart on the left, options on the right](../%F0%9F%93%B8Shots/smith-chart-clock.png)

## Before you start

- Use a current version of Chrome, Edge, Firefox or Safari.
- You do not need a server, a network or an account.
- The clock uses the time of your computer.

## Start

1. Open the file `smith_chart_clock.html` in the browser.
2. In the APK.audio OS, open the **Smith Chart Clock** tile instead.
3. As an alternative, open the Clock window and select the Smith Chart tab.

## The screen

| Area | Content |
|---|---|
| Chart | Grid, hands, traces, the RF probe readout, the wheel readings, the local time and the sum |
| Parameter strip | Rulers below the chart: SWR, losses and coefficients at one radius |
| Time Travel & Simulation | The **LIVE** button, five time sliders, time lapse and presets |
| Date DNA & Mood Engine | A colour that the date makes, and the colour engine selector |
| Chart & Vector Options | Zoom, plot pair, trail length, logged pairs and the layer table |
| Readout cards | Phasor sum, day history, normalized time and filled formulas |

## Operate

### Read the time

1. Find the local time in the lower left corner of the chart.
2. Read the hour, minute and second wheels in the upper right corner.
3. Follow the Σ arm to see the sum of the two plotted wheels.

The left end of the horizontal axis is 00:00. The centre is 12:00. The right end is 24:00.

### Set a different time

1. Move one of the sliders **Year**, **Month**, **Day**, **Hour** or **Minute**.
2. The button shows **CUSTOM**. The clock holds that time.
3. Click the button to return to **LIVE**.

To use a stored date, click a button below **HISTORICAL PRESETS**.

### Run a time lapse

1. Click one of these buttons:
   - **Today in 30 s**
   - **Today in 1 min**
   - **Today in 5 min**
   - **A week in 30 s**
   - **A year in 1 min**
2. The lapse repeats until you stop it.
3. Click **Stop lapse**.

### Change which field drives which wheel

1. Find the two selectors at the right of a time slider.
2. In **Angle**, select the wheel that the field turns.
3. In **Length**, select the arm, corner or side that the field stretches.

### Probe the chart

1. Move the pointer on the chart.
2. Read |Γ|, Z and VSWR in **RF PROBE METRICS**. Z uses a reference of 50 Ω.

### Zoom and pan

1. Turn the mouse wheel on the chart to zoom. The maximum is 24 times.
2. Drag the chart to move it.
3. Double-click, or click **Fit**, to show the full chart.

### Choose what the chart draws

1. Select a pair in **Primary intersection**.
2. Set **Trail** from 15 minutes to 24 hours.
3. Select more pairs below **LOGGED INTERSECTIONS**.
4. In the layer table, set **On**, colour, weight and style for each layer.
5. Click the reset button on a row to restore that layer.

### Save a picture or hear the seconds

1. Click **Snapshot PNG** to download the chart.
2. Click **Audio Tick** to hear a short sound each second.

### Read the help panel

1. Press F1, or click the **?** button.
2. Press Esc to close the panel.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The time does not move | The button shows **CUSTOM** | Click the button to return to **LIVE** |
| The sliders move without your input | A time lapse runs | Click **Stop lapse** |
| You cannot hear the tick | The browser has no Web Audio, or the sound output is off | Read the message on the page, then check the output |
| The chart shows only a part | The chart is zoomed | Double-click the chart |
| The chart is small | The window is low | Make the window taller |

## Limits

- The clock is a picture of time in RF terms. It does not measure a signal.
- The page does not save your settings. A reload restores the defaults.
- The year slider covers 1900 to 2100.
- The year wheel shows the last two digits of the year.
