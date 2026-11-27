# Fuel Queue Simulator

How many pumps keep the mean wait at a crisis-era fuel station under one hour? This project is a verified M/M/c discrete-event simulation with confidence intervals, extended with the 2022 crisis rules (QR fuel-quota refusals and tanker deliveries that can run the station dry), plus an interactive 3D demo in the browser.

**Live demo:** https://chamikalakshan.github.io/Sri-Lankan-Fuel-Queue-Simulation/ &nbsp;·&nbsp; [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/chamikalakshan/Sri-Lankan-Fuel-Queue-Simulation/blob/main/notebook/Sri-Lankan-Fuel-Queue-Simulation.ipynb)

![3D web demo: cars and tuk-tuks queue for two pumps at a Sri Lankan fuel station, with palms, paddy fields and hill country](figures/demo_3d_day.png)

## The problem

During Sri Lanka's 2022 fuel crisis, drivers queued for hours at filling stations. This project models one station as a single first-come, first-served line feeding 1–4 identical pumps and asks:

> At an assumed peak of **29.5 vehicles/hour**, what is the smallest number of pumps that keeps the long-run **mean wait before refuelling below 60 minutes**? How does that change if mean pump occupancy falls from an assumed **4 minutes** to a hypothetical **3 minutes** (including a QR quota check)?

All rates are illustrative assumptions, not measurements.

## Quick start

- **Notebook:** click *Open in Colab*, then choose *Runtime → Run all*. It needs no setup and finishes in a few minutes on a free CPU runtime. To run it locally:
  ```bash
  pip install -r requirements.txt
  jupyter notebook notebook/Sri-Lankan-Fuel-Queue-Simulation.ipynb
  ```
- **Demo:** open the live link above, or double-click `docs/index.html`. It is client-side only. The 3D view loads three.js from a CDN and falls back to a 2D view when offline.

## User guide

Set the arrival rate, mean pump occupancy, number of pumps, an optional balking threshold and the 2022 crisis rules (QR check with a refusal rate, and a tanker every 12, 24 or 48 hours). Then press **Start**, **Pause** or **Reset** and watch a 3D Sri Lankan station (three.js: coconut palms, paddy fields, hill country, tuk-tuks and cars, day and night modes, orbit camera) as vehicles queue, refuel and leave. One-click scenarios, a plain-language verdict, the smallest pump count that meets the target, a first-visit guide, light and dark themes and keyboard shortcuts make it easy to explore. The demo shows the live mean wait, drivers turned away and the fuel in the tank. Its verdict uses the exact formula where one exists, and quick browser simulations with a 95% CI for the crisis rules. QR scan pop-ups, a NO PETROL banner and a tanker truck show the crisis as it happens. See **[USER_GUIDE.md](USER_GUIDE.md)** for details, a labelled screenshot and scenarios to try.

## Model and maths

- Arrivals are Poisson with rate $\lambda$. Pump occupancy is exponential with mean $s$, so $\mu = 60/s$ veh/h per pump. The queue is stable only if $\rho = \lambda/(c\mu) < 1$.
- A next-event engine jumps from one arrival or completion to the next. At a shared timestamp it releases pumps, then serves drivers already waiting, then adds new arrivals. The head of the line takes the lowest-numbered free pump.
- Each run uses warm-up, measurement and drain. Mean wait is averaged over the arrival cohort, and mean queue length is time-weighted.
- There are 30 independent seeded replications per configuration, with Student-$t$ 95% confidence intervals.
- Analytic benchmark (Erlang-C): $W_q = P(\text{wait})/(c\mu-\lambda)$ and $L_q=\lambda W_q$.
- Crisis extension: each QR scan takes 20–30 s, and a share $q$ of drivers are refused and leave. A tank with random tanker gaps closes the pumps when it is dry. For one pump this is checked against the exact Pollaczek–Khinchine formula $W_q=\lambda E[S^2]/(2(1-\rho))$.

Full equations, derivations and the numerical-accuracy discussion are in **[THEORY.md](THEORY.md)**.

## Verification

![Simulation vs Erlang-C](figures/verification_erlang_c.png)

- Hand-traced fixtures reproduce exactly. The waits are [0, 2, 3] min with one pump and [0, 0, 1] min with two, including tie and boundary rules.
- Simulated mean wait and queue length match M/M/1 and Erlang-C within tolerances fixed in advance (1 min and 0.45 vehicles), Little's law holds to within 0.2%, and the limiting cases pass (very low demand and zero demand).
- **Second, independent check:** the full waiting-time distribution $P(W_q>t)$ matches the analytic tail within 0.02.
- **Error scaling:** the Monte Carlo RMSE falls with a log–log slope of −0.43 (theory −0.5).
- **Crisis model:** a hand-traced fuel example gives waits of exactly [0, 4, 5] min, an unlimited tank reproduces the core engine exactly, and one pump matches Pollaczek–Khinchine (4.31 vs 4.25 min). The notebook prints 41 PASS checks; the demo repeats 5 of them in the browser.

![Second check and convergence](figures/second_check_and_convergence.png)

## Concepts applied

This project applies next-event time-advance discrete-event simulation of a multi-server FCFS queue, and inverse-transform random variate generation with independent seeded streams. It uses Monte Carlo estimation with confidence intervals from independent replications, justified by the law of large numbers and the central limit theorem. It also uses continuous-time birth–death Markov chains (M/M/1, M/M/c Erlang-C, and the finite M/M/c/N chain for balking), Little's law and the PASTA property. Initialisation-bias control uses run lengths scaled to the queue's relaxation time. The crisis extension treats the fuel stock as event-driven state alongside the queue, and checks it against the M/G/1 Pollaczek–Khinchine formula.

## Results

| Scenario at 29.5 veh/h | 2 pumps: mean wait [95% CI] | 3 pumps | Smallest supported count |
|---|---|---|---|
| 4-min baseline (ρ = 0.983 with 2 pumps) | 109.1 [102.5, 115.8] min | 1.68 [1.61, 1.76] min | **3 pumps** |
| 3-min QR scenario (ρ = 0.738 with 2 pumps) | 3.64 [3.47, 3.81] min | 0.45 [0.43, 0.47] min | **2 pumps** |

![Mean wait vs pumps](figures/results_wait.png)

- **Balking extension** (a driver leaves if 5 or more are waiting): with two baseline pumps the wait drops to 4.5 min, but 12% of drivers are turned away. The results match the exact M/M/c/N formulas.
- **Sensitivity sweep:** the two-pump answer flips within about 1 veh/h or 0.25 min of the peak. Pump occupancy drives the wait slightly more than demand does (elasticities of 5.1 and 4.1).

![Sensitivity sweep](figures/sensitivity_sweep.png)

- **Crisis extension** (peak, two 3-minute QR pumps): refusing 0–30% of drivers cuts the wait from 3.1 to 1.05 min. One 6,600 L tanker a day covers only 93% of peak demand, so without refusals the line grows without limit. At 20% refused the tank is dry 0.5% of the time and the wait is about 4.5 min. **With one tanker a day, the station copes only because the quota turns some drivers away.**

![Crisis extension](figures/crisis_quota_tanker.png)

**Limitations and future work.** Every input is assumed (including refusal rates, tanker sizes and gaps), so the model is verified but not validated. Arrivals have a constant rate, with no surges when a tanker is announced; there is no reneging, and pumps never break down. Future work: time-varying demand fitted to station counts, measured refusal and delivery data, reneging, power cuts, and validation against observed queues.

## Key references

- A. M. Law, *Simulation Modeling and Analysis*, 5th ed., McGraw-Hill, 2015.
- D. Gross et al., *Fundamentals of Queueing Theory*, 4th ed., Wiley, 2008.
- J. D. C. Little, “A proof for the queuing formula: L = λW,” *Oper. Res.*, 1961. doi:10.1287/opre.9.3.383
- W. Whitt, “Planning queueing simulations,” *Management Science*, 1989. doi:10.1287/mnsc.35.11.1341

The full list is in **[REFERENCES.md](REFERENCES.md)**.

## AI assistance

AI coding and writing assistants (Claude, used as an agent) helped write the simulator, the demo and the documentation. Every result was run and checked against hand calculations and the analytic formulas. A detailed log of prompts and outputs is kept privately.

## Licence and data credits

Code is released under the [MIT licence](LICENSE). The project uses no external datasets; all inputs are assumed values documented in [data/README.md](data/README.md). The 3D vehicles come from the [Kenney Car Kit](https://kenney.nl/assets/car-kit) (CC0 1.0), and [three.js](https://threejs.org) (MIT) is loaded from jsDelivr. Tuk-tuks, the station and the landscape are modelled in code.

**Trademark notice.** The CEYPETCO name and logo on the roadside sign appear only for illustrative context of a Sri Lankan filling station. This is an independent educational project, not affiliated with, endorsed by or sponsored by Ceylon Petroleum Corporation; the name and logo belong to their owner. Background on the National Fuel Pass comes from public ICTA and Central Bank of Sri Lanka material (see REFERENCES.md).
