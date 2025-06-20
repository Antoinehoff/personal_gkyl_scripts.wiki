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
