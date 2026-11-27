# Theory

## 1. Model

One first-come, first-served (FCFS) line feeds $c$ identical pumps.

| Symbol | Meaning | Units |
|---|---|---|
| $\lambda$ | arrival rate, whole station | veh/h ($\lambda/60$ per min in code) |
| $s$, $\mu=60/s$ | mean pump occupancy; service rate per busy pump | min; veh/h |
| $a=\lambda/\mu$, $\rho=a/c$ | offered load; utilisation | – |
| $W_q$, $L_q$ | mean wait before refuelling; mean number waiting | min; vehicles |

The assumptions are:
- Poisson arrivals (exponential gaps);
- exponential, independent pump occupancy;
- unlimited waiting space;
- fuel always available;
- no balking in the core model.

A steady state exists only if $\rho<1$.

## 2. Random variate generation

If $U\sim\mathrm{U}(0,1)$, then $T=-\ln(1-U)/r$ is exponential with rate $r$, because $P(T\le t)=P(U\le 1-e^{-rt})=1-e^{-rt}$. The code uses `log1p(-u)` and redraws $u=0$. Arrival and service times come from separate generators seeded by `numpy.random.SeedSequence([seed, study, stream])`. That makes every replication independent and reproducible, and it allows common random numbers across scenarios.

## 3. Next-event algorithm

The state is the clock, a FIFO deque, the vehicle on each pump, each pump's completion time ($\infty$ if idle) and the next arrival. The loop runs:

1. $t \leftarrow \min(\text{next arrival}, \min_p \text{completion}_p)$.
2. Release every pump finishing at $t$, in pump order.
3. Dispatch waiting drivers to free pumps, lowest-numbered pump first.
4. Append each arrival at $t$, or turn it away under balking, then dispatch.
5. Assert conservation (arrived = waiting + at pumps + departed + balked) and that no pump is idle while drivers wait.

Event advance has no time step, so there is no truncation error.

## 4. Analytical results

The number on site is a birth–death chain with birth rate $\lambda$ and death rate $\min(n,c)\mu$. Balancing the flows gives $p_n\propto a^n/n!$ for $n\le c$ and $p_n\propto (a^c/c!)\rho^{n-c}$ for $n>c$. Summing these gives Erlang-C:

$$P(\text{wait})=\frac{\frac{a^c}{c!(1-\rho)}}{\sum_{n=0}^{c-1}\frac{a^n}{n!}+\frac{a^c}{c!(1-\rho)}},\qquad W_q=\frac{P(\text{wait})}{c\mu-\lambda},\qquad L_q=\lambda W_q.$$

Conditional on waiting, the wait is exponential with rate $c\mu-\lambda$, so $P(W_q>t)=P(\text{wait})e^{-(c\mu-\lambda)t}$. For $c=1$ the formulas reduce to $W_q=\rho/(\mu-\lambda)$ and $L_q=\rho^2/(1-\rho)$.

**Balking at $K$ waiting drivers.** The chain is truncated at $N=c+K$. By PASTA, $P(\text{balk})=p_N$, and by Little's law with the admitted rate, $W_q=L_q/[\lambda(1-p_N)]$.

## 5. Output analysis

- **Window.** Warm up over $[0,B)$, measure over $[B,E)$, then drain. The mean wait is averaged over vehicles arriving in $[B,E)$. The mean queue length is $\frac1{E-B}\int_B^E Q(t)\,dt$, which equals the sum of each vehicle's waiting interval clipped to the window.
- **Run length.** The relaxation time is $\tau\approx 1/[c\mu(1-\sqrt\rho)^2]$. Each run uses $B=2\tau$ and $M=20\tau$, with floors of 2,000 and 20,000 min and a cap of 600,000 min.
- **Intervals.** Independent run means give $\bar y\pm t_{0.975,R-1}\,s_y/\sqrt R$. Consecutive waits are correlated, so they are never treated as independent.
- **Decision rule.** A configuration counts as below the target only if the whole 95% CI is below 60 min.

## 6. Verification summary

| Check | Result |
|---|---|
| Hand-traced fixtures, tie rule, window boundaries, time-weighting | exact |
| M/M/1 (8.000 min) | 7.466 [7.176, 7.755], within the 1-min tolerance |
| M/M/2, 24 veh/h (7.111 min) | 6.911 [6.544, 7.278] |
| M/M/3, 29.5 veh/h (1.660 min) | 1.662 [1.611, 1.712] |
| M/M/2, 3-min occupancy (3.578 min) | 3.614 [3.460, 3.768] |
| Little's law inside the simulation | within 0.2% |
| Wait tail $P(W_q>t)$, $t=0\ldots30$ min | within 0.02 |
| RMSE vs $N$ runs | slope −0.43 (theory −0.5) |
| Balking vs exact M/M/c/N | balk fraction within 0.002, wait within 0.05 min |
| Fuel fixture (tanker at minute 5) | waits exactly [0, 4, 5] min, litres balance |
| Unlimited tank vs core engine | all 4,373 waits identical |
| One pump with QR scans vs Pollaczek–Khinchine | 4.31 [4.16, 4.45] vs 4.25 min |

The M/M/1 target lies just outside its CI. Three further sets of 100 replications (7.84, 8.10 and 8.03 min) and one 2-million-minute run (7.97 min) show this was sampling variation, not bias. Near capacity (ρ = 0.983), the notebook's Cell 11 shows the 30 run means spread from 77 to 155 min, and a fresh seed set gives 122 [105, 140] min, which covers the Erlang-C value of 117.

## 7. Crisis extension: QR quota refusals and tanker deliveries

**Pump time with the QR check.** $S = U + B\,F$, where the scan $U\sim\mathrm{U}(a,b)$ with $a=20$ s and $b=30$ s; $B=0$ with probability $q$ (quota used up, so the driver leaves after the scan) and $B=1$ otherwise; and $F$ is an exponential refuel with mean $f=s-\tfrac{a+b}{2}$. Then

$$E[S]=\tfrac{a+b}{2}+(1-q)f,\qquad E[S^2]=\tfrac{a^2+ab+b^2}{3}+(1-q)\big((a+b)f+2f^2\big).$$

For one pump, the Pollaczek–Khinchine formula gives the exact mean wait for any pump-time distribution:

$$W_q=\frac{\lambda E[S^2]}{2(1-\rho)},\qquad \rho=\lambda E[S].$$

With several pumps there is no closed form, so the extension is estimated by simulation, and the one-pump case is the verification target.

**Fuel stock.** The tank holds up to 13,600 L and starts with 6,600 L. A refuel takes 10 L when it starts, and refused drivers take 0 L. A 6,600 L tanker arrives on average every $T$ hours, with each gap uniform on $[0.5T, 1.5T]$. Pumps close while the tank holds less than one fill, and drivers keep waiting. At a shared timestamp the order is: release pumps, then add any delivery, then dispatch, then add arrivals. A steady state requires the supply ratio $\dfrac{6600/T}{\lambda(1-q)\cdot 10}>1$. When it is at most 1, the model reports no steady state instead of an estimate.

**Statistics.** Besides the cohort mean wait, each run records the share of drivers refused and the fraction of the measurement window with the tank dry. Fuel scenarios use 3 days of warm-up and 30 days of measurement, with 20 replications sharing driver streams across refusal rates (common random numbers).
