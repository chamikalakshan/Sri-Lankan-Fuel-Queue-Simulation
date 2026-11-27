# User guide: web demo

**Open it:** use the GitHub Pages link in the README, or double-click `docs/index.html`. It works offline in current Chrome, Edge and Firefox.

![Labelled screenshot](figures/demo_screenshot_labelled.png)

| # | Element | What it does |
|---|---|---|
| 1 | Quick scenarios | One click loads and starts a scenario: **Busy day** (24 cars/h, 2 pumps), **Crisis peak** (29.5, 2 pumps), **Add a 3rd pump**, **QR fuel pass** (3-min service) and **Drivers give up** (balking at 5+). The active scenario is highlighted. |
| 2 | Station settings | **Cars arriving** (λ, 1–40 per hour), **Time at the pump** (s, 2–6 min), **Number of pumps** (1–4) and **Drivers give up when** (balking threshold: never, any wait, 2+, 5+, 10+). You can change settings while a run is going; the simulation restarts and a message confirms it. |
| 3 | Playback and workload | One **Start / Pause** button and a **Reset** button, plus animation **speed** (Slow, Normal, Fast, Turbo; it never changes results) and an optional random **seed**. The **Pump workload** bar shows ρ = λs/(60c) with a plain-language status (Comfortable, Near capacity, Overloaded). Shortcuts: **Space** starts or pauses, **R** resets. |
| 4 | Live 3D station | A Sri Lankan filling station with coconut palms, paddy fields, hill country and a dagoba. Cars and tuk-tuks arrive on the road, wait in a snaking first-come, first-served line and drive to the lowest-numbered free pump; a green ring shows refuelling progress. Drivers who balk drive past. A roadside **LIVE QUEUE** board and the top-left chips show the clock and number waiting. **Drag** to rotate, **scroll** to zoom, **right-drag** to pan. Without WebGL or internet the page switches to a 2D view. |
| 5 | Live readouts | **Waiting now**, **Average wait so far** (with a bar against the 60-minute target), **Pumps busy** (one square per pump) and **Drivers gave up**. These are finite-run numbers from the live simulation. |
| 6 | Verdict | The exact long-run answer from the Erlang-C formula: **Meets** or **Misses the 1-hour target** (or **keeps growing** when overloaded), the long-run average wait, and the **smallest number of pumps that meets the target**, with every pump count compared. |
| 7 | View tools | **Night** lighting, **Reset view** for the camera, and **2D** to swap to the flat animation. |

Below the verdict, three tabs give the **Pumps vs wait** chart (Erlang-C with the notebook's 30-run 95% CIs where available), the **Notebook checks** (fixture replay and the 30-run busy-day check, which run automatically), and **How it works**. The **Guide** button reopens the short first-visit tour, and the moon or sun button switches between light and dark themes.

## Try this

1. Click **Busy day** (24 cars/h, 4 min, 2 pumps). The mean wait settles near 7 min, and Erlang-C gives 7.11 min.
2. Click **Crisis peak**. The line keeps growing and the verdict says the 1-hour target is missed (about 2 h).
3. Click **Add a 3rd pump** or **QR fuel pass**. The wait falls to a few minutes and the verdict turns green.
4. Click **Drivers give up**. The wait stays short, but roughly 1 in 8 drivers leaves.

## Reading the outputs and limitations

The 3D animation only reads the engine state; drive times are scaled to the simulated clock and never affect the statistics. The live mean includes the empty start and a short horizon, so it is a finite-run number, noisy and biased low near capacity. Use the notebook for estimates with confidence intervals. All inputs are assumed. The model has constant-rate arrivals, an unlimited supply of fuel and identical pumps.
