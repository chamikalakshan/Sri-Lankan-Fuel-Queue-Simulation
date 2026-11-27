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

The M/M/1 target lies just outside its CI. Three further sets of 100 replications (7.84, 8.10 and 8.03 min) and one 2-million-minute run (7.97 min) show this was sampling variation, not bias.
