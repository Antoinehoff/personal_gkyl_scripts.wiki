All 3x2v adaptive source simulations that were meant to compensate all losses of particle showed an increase of the number of particle instead of keeping it constant.
In general, the amplitude of this error is small if we compare it to the source injection rate. For example, the NT coarse case ([input file](https://github.com/user-attachments/files/20842058/NT_coarse_input.txt)
) shows a $\sim 0.1\times 10^{19}$ variation of the number of particle in $\sim 1$ ms (see figure below).

![ee541865-9501-45da-a2a2-42fa28d7fb21](https://github.com/user-attachments/assets/9825a1d6-258a-40d9-b765-ad764b211671)

This increases represents a $10^{21}$ particle/s source which represents $<10$% of the source rate.

![f0f79622-5233-4e58-ae3d-b070589cd988](https://github.com/user-attachments/assets/574a84bd-50e8-426f-b082-9ff34a97cf78)

We observe a gap between the total particle injection rate of the source and the total particle loss through the boundary that only explains partly the increase of particle number observed as the gap is more of the order of $5$% of the total source rate.

### Stage‐adapted vs. step‐adapted sourcing

We compare adapting the source at each step (end of RK stage) or at each RK stage.

We do not see an effect of adapting the source at each stages vs. each steps.

The figures below shows the source rates, boundary losses, total number of density and its time derivative with:
- step-adapted for $t<600$ $\mu s$,
- stage-adapted sources for $t\geq600$ $\mu s$. 

![e3e8c6ef-ea39-446e-a775-d4979a35d473](https://github.com/user-attachments/assets/53e593f1-723b-4070-be36-c3d770153d05)

![a2ef94a4-67c9-4db4-a5be-63f15c204be4](https://github.com/user-attachments/assets/0edc5174-c1f3-400f-9713-9d2830a8b700)

We can compare the timings between stage-adapted and step-adapted simulations.
[timings_adapt_stage.txt](https://github.com/user-attachments/files/20842488/timings_adapt_stage.txt)
[timings_adapt_step.txt](https://github.com/user-attachments/files/20842531/timings_adapt_step.txt)

| Metric | Stage Adaptation | Step Adaptation | Difference |
|--------|------------------|-----------------|------------|
| **Total Time Loop** | 82.24 sec | 69.31 sec | **-15.7%** |
| **Forward Euler Time** | 50.61 sec (61.55%) | 51.00 sec (73.59%) | +0.8% time, +12% relative |
| **Sources (charged)** | 17.41 sec (34.39%) | 4.13 sec (8.10%) | **-76.3%** |
| **Field Solves** | 6.68 sec (8.13%) | 6.77 sec (9.77%) | +1.3% time, +1.6% relative |
| **Boundary Conditions** | 6.51 sec (7.91%) | 6.37 sec (9.19%) | -2.1% time, +1.3% relative |
| **Forward Euler Calls** | 882 | 890 | +8 calls |
| **RK Stage-2 Failures** | 138 | 141 | +3 failures |
| **RK Stage-3 Failures** | 6 | 8 | +2 failures |
| **Max RK Stage-2 dt diff** | 1.674 | 1.712 | +2.3% |
| **Time Stepper Arithmetic** | 1.78 sec (2.16%) | 1.78 sec (2.57%) | 0% time, +0.4% relative |
| **Total Accounted Time** | 79.76% | 95.13% | **+15.4%** accounting |