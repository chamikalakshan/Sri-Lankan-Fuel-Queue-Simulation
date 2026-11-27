# User guide: web demo

**Open it:** use the GitHub Pages link in the README, or double-click `docs/index.html`. It works offline in current Chrome, Edge and Firefox.

![Labelled screenshot](figures/demo_screenshot_labelled.png)

| # | Element | What it does |
|---|---|---|
| 1 | Parameters | **Arrival rate λ** (1–40 veh/h, whole station). **Mean pump occupancy s** (2–6 min; 4 = baseline, 3 = hypothetical QR scenario). **Pumps c** (1–4). **Balking threshold K** (off, 0, 2, 5, 10): a driver leaves if every pump is busy and K or more are waiting. **Speed** (simulated minutes per real second; animation only). **Seed** (repeatable runs). |
| 2 | Start / Pause / Reset | Start begins or resumes a run. Pause freezes the clock. Reset clears everything. Parameters stay frozen during a run, so change them after Reset. |
| 3 | Status | Shows ρ = λs/(60c). Red means ρ ≥ 1: no steady state, and the line grows without limit. |
| 4 | Live station (3D) | Cars arrive on the road, wait in a snaking first-come, first-served line, and drive to the lowest-numbered free pump. A green ring above the car shows refuelling progress; then the car leaves. With balking on, turned-away drivers drive past on the road. Lines longer than 35 cars show a “+N more waiting” label. A roadside sign shows live statistics. **Drag** to orbit, **scroll** to zoom, **right-drag** to pan. **Night** switches the lighting, **Reset view** restores the camera, and **2D view** swaps to the flat animation. Without WebGL or internet (three.js comes from a CDN), the page uses the 2D view automatically. |
| 5 | Statistics | Simulated time, number waiting, pumps busy and utilisation, **mean wait so far** (with n), time-weighted mean queue, Erlang-C target and balked count. |
| 6 | Chart | Erlang-C mean wait for 1–4 pumps at the current λ and s (log scale), with the 60-minute target line. Amber marks show the notebook's 30-run mean and 95% CI when λ ∈ {10, 24, 29.5} and s ∈ {3, 4}. A green ring shows this run's mean. |
| 7 | Reference checks | Runs automatically on load. **Fixture replay:** waits [0, 2, 3] and [0, 0, 1] min, with means within 1e-9 of 5/3 and 1/3. **Starter case:** 30 browser replications of 24 veh/h, 4 min, 2 pumps must be within 1.0 min of the notebook's 7.222 min. A typical result is 7.135 min. |

## Try this

1. Set 24 veh/h, 4 min and 2 pumps, then press **Start**. The mean wait settles near 7 min, and Erlang-C gives 7.11 min.
2. Press **Reset**, set λ = 29.5 and start again. The line keeps growing, and the chart shows 117 min for two pumps.
3. Press **Reset**, then add a third pump or set s = 3. The wait falls to a few minutes.
4. Set K = 5 with two 4-minute pumps. The wait stays short, but roughly 1 in 8 drivers leaves.

## Reading the outputs and limitations

The 3D animation only reads the engine state; drive times are scaled to the simulated clock and never affect the statistics. The live mean includes the empty start and a short horizon, so it is a finite-run number, noisy and biased low near capacity. Use the notebook for estimates with confidence intervals. All inputs are assumed. The model has constant-rate arrivals, an unlimited supply of fuel and identical pumps.
