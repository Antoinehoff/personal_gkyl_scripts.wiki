## Overview
This report documents recent simulation results testing parameter modifications in TCV simulations.

### 1. Corrected Q-Profile (with Shafranov Shift)
- **Implementation**: Applied Shafranov shift correction to q-profile.
- **Method**: Restart from quasi-steady state obtained with incorrect q-profile.
- **Results**: 
  - Minimal impact on species kinetic profiles.
  - Previous simulations remain valid (not compromised by incorrect q-profile).
  - Effects observed both for NT and PT.

|  | |
|---|---|
|![](figures/NT_baseline_qshaf_density.png) _OBMP densities, NT baseline resolution simulation, restart with Shaf shift in q-prof._| |
|![](figures/NT_baseline_qshaf_temperature.png) _OBMP temperatures, NT baseline resolution simulation, restart from NT baseline, Shaf shift in q-prof._| |

### 2. Recycling Source Position
- **Modification**: Moved recycling source closer to limiter ($\sigma_{src,x} = 0.5 L_x \rightarrow 0.7 L_x$)
- **Motivation**: Discussion with Greg on improving physical coherence relative to the results of Coroado et al. 2022. The previous position was inspired solely by the result on ionization rate but half of the neutral-ion process is related to charge exchange, which occurs closer to the limiter.


- **Results**:
  - Reduced ion temperature depletion ✅
  - Lowered electron SOL temperature ✅
  - Effects observed both for NT and PT.

|  | |
|---|---|
| ![](figures/NT_baseline_qshaf_mvsrc_src_ni.png) | ![](figures/NT_baseline_src_ni.png) |
| _Ion source density injection with $\sigma_x=0.7x_{LCFS}$ (left), and $\sigma_x=0.5x_{LCFS}$ (right)._ |
|||
| ![](figures/NT_baseline_qshaf_mvsrc_dens.png) |  |
| _OBMP densities, NT baseline resolution, restart from NT baseline simulation with Shafranov shift in q-profile and source moved closer to limiter._|
|||
| ![](figures/NT_baseline_qshaf_mvsrc_temp.png) |  |
|_OBMP temperatures, NT baseline resolution simulation, restart with Shafranov shift in q-profile and source moved closer to limiter._|

### 3. Increase Parallel Resolution
- **Modification**: Increased parallel resolution from 12 to 32 in coarse resolution simulations.
- **Status**: Restarts in queue.
- **Results**:
  - The quasi-steady state reached in coarse simulation with $N_z=12$ is destabilized by the increase in parallel resolution.
  - Needs to be run longer to see what it will converge towards.

|  | |
|---|---|
|![](figures/PT_coarse_Nz32.png)| |
|_Time evolution of OBMP profiles, PT coarse resolution, restart from 2ms PT coarse sim with $N_z=32$._||

### 4. Reduction of the Collision Frequency
- **Previous value**: $\nu_{frac}=0.5$
- **New values tested**: $\nu_{frac}=0.1$
- **Results**: 
  - A reduction of collision yields unphysical results. In particular, the electron temperature rises significantly, and the ion temperature decreases, especially in the SOL region. This is likely due to the reduced collisionality leading to less effective energy transfer between electrons and ions. 
  - ➡️ A high enough collision frequency is crucial to obtain physically realistic temperature profiles.

|  | |
|---|---|
|![](figures/PT_coarse_nu01_dens.png)| |
| _OBMP densities, PT coarse resolution simulation, start from scratch, $nu_{frac}=0.1$._ | |
|||
| ![](figures/PT_coarse_nu01_temp.png) |
_OBMP temperatures, PT coarse resolution simulation, start from scratch, $nu_{frac}=0.1$._|