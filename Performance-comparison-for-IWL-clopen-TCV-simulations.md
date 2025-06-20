# Performance Comparison for IWL Clopen TCV Simulations

## Overview

This report analyzes the performance of three different TCV (Tokamak à Configuration Variable) gyrokinetic simulations with varying grid resolutions and computational resources. All simulations use the IWL (Ion Wall Loss) boundary condition with adaptive sources and run for 200 time steps on NERSC Perlmutter GPU nodes.

## Simulation Configurations

| Configuration | Grid Resolution | Nodes | GPUs | Total Grid Points | Forward Euler Calls | RK Stage-2 Failures |
|---------------|----------------|-------|------|-------------------|---------------------|---------------------|
| Low-res | 24×16×12×12×8 | 1 | 4 | ~0.055M | 602 | 1 |
| Medium-res | 48×32×16×12×8 | 2 | 8 | ~0.295M | 656 | 28 |
| High-res | 96×64×16×12×8 | 4 | 16 | ~1.18M | 608 | 4 |

*Note: Each Perlmutter GPU node contains 4 NVIDIA A100-PCIE-40GB GPUs*

## Key Performance Metrics

### Total Runtime Comparison

| Configuration | Total Time Loop (sec) | I/O Time (sec) | Total Runtime (sec) |
|---------------|----------------------|----------------|---------------------|
| Low-res | 30.1 | 1.0 | 31.1 |
| Medium-res | 87.0 | 2.6 | 89.6 |
| High-res | 206.5 | 6.5 | 213.0 |

### Scaling Analysis

- **2x resolution increase (Low → Medium)**: 2.9x runtime increase
- **4x resolution increase (Low → High)**: 6.9x runtime increase
- **Parallel efficiency**: The scaling is sublinear, suggesting communication overhead and load balancing challenges

### Time Step Stability

The simulations show different numerical stability characteristics:

- **Low-res**: Very stable with only 1 RK stage-2 failure (dt reduction of 1.02%)
- **Medium-res**: Less stable with 28 RK stage-2 failures (dt reductions of 1.06-3.72%)
- **High-res**: Moderately stable with 4 RK stage-2 failures (dt reductions of 1.03-1.41%)

## Detailed Performance Breakdown

### Forward Euler Computation

The Forward Euler step is the dominant computational component:

| Configuration | Forward Euler Time (sec) | % of Total Loop | Time per Call (ms) |
|---------------|--------------------------|-----------------|-------------------|
| Low-res | 19.4 | 64.4% | 32.2 |
| Medium-res | 52.5 | 60.4% | 80.1 |
| High-res | 101.2 | 49.0% | 166.4 |

### Major Computational Components (% of Forward Euler time)

| Component | Low-res | Medium-res | High-res |
|-----------|---------|------------|----------|
| Collision terms | 50.8% | 55.3% | 52.8% |
| Collisionless terms | 21.0% | 22.5% | 22.7% |
| Collision moments | 15.2% | 9.1% | 6.6% |
| Sources | 11.9% | 11.4% | 13.5% |
| Boundary fluxes | 6.0% | 5.8% | 8.7% |

### Field Solve Performance

The Poisson field solver scales significantly with resolution:

| Configuration | Field Solve Time (sec) | % of Total Loop | Scaling Factor |
|---------------|------------------------|-----------------|----------------|
| Low-res | 4.5 | 14.8% | 1.0x |
| Medium-res | 13.7 | 15.8% | 3.1x |
| High-res | 42.9 | 20.8% | 9.5x |

The field solver shows the worst scaling behavior, increasing from 15% to 21% of total runtime as resolution increases.

### Boundary Conditions

Boundary condition enforcement also scales poorly:

| Configuration | BC Time (sec) | % of Total Loop | Scaling Factor |
|---------------|---------------|-----------------|----------------|
| Low-res | 3.1 | 10.3% | 1.0x |
| Medium-res | 12.5 | 14.4% | 4.0x |
| High-res | 42.1 | 20.4% | 13.6x |

## I/O Performance

Data output times scale with both grid size and data volume:

| Configuration | Total I/O (sec) | Species Diag Write (sec) | f write (sec) |
|---------------|----------------|-------------------------|---------------|
| Low-res | 1.0 | 0.57 (56%) | 0.37 (36%) |
| Medium-res | 2.6 | 1.42 (55%) | 1.01 (39%) |
| High-res | 6.5 | 3.56 (55%) | 2.67 (41%) |

## Performance Bottlenecks

### 1. Field Solver Scaling
The Poisson equation solver shows the worst scaling (9.5x for 4x resolution increase), suggesting:
- Communication-bound operations
- Poor load balancing for sparse matrix operations
- Potential for algorithmic improvements

### 2. Boundary Condition Overhead
Boundary condition enforcement scales at 13.6x for 4x resolution increase, indicating:
- Excessive communication for boundary data exchange
- Potential inefficiencies in ghost cell updates

### 3. Time Step Stability
Medium resolution shows the most RK failures, suggesting:
- Numerical instabilities at intermediate resolutions
- Need for adaptive time stepping optimization

## Recommendations

### Short-term Optimizations
1. **Improve field solver scaling** through better preconditioning or alternative solvers
2. **Optimize boundary condition communication** with reduced ghost cell exchanges
3. **Implement adaptive time stepping** to reduce RK failures

### Long-term Improvements
1. **Load balancing analysis** for better GPU utilization
2. **Communication pattern optimization** for multi-node scaling
3. **Memory bandwidth optimization** for collision term computations

## Conclusion

The TCV IWL simulations demonstrate reasonable scaling behavior for the Forward Euler computations but suffer from poor scaling in field solves and boundary condition enforcement. The 4x increase in resolution leads to a 6.9x increase in runtime, with parallel efficiency decreasing at higher resolutions. Future optimization efforts should focus on the field solver and inter-node communication patterns to improve scaling to larger problem sizes.

The collision terms remain the dominant computational cost (50-55% of Forward Euler time) across all resolutions, indicating good algorithmic stability but also highlighting the importance of optimizing these calculations for maximum performance.