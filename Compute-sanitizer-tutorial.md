# NVIDIA Compute Sanitizer Tutorial

## Overview
NVIDIA Compute Sanitizer is a suite of tools for debugging CUDA applications. It helps detect memory errors, race conditions, and synchronization issues in GPU code.

## Available Tools

### 1. Memory Checker (`memcheck`)
**Purpose:** Detects memory access errors and memory leaks in CUDA applications.

**What it finds:**
- Out-of-bounds memory accesses
- Use of uninitialized memory
- Memory leaks (allocations without corresponding deallocations)
- Invalid memory deallocations
- Misaligned memory accesses

**Example command:**
```bash
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10 | tee memcheck_test.log
```

**When to use:** When you suspect memory corruption, crashes, or want to verify proper memory management.

### 2. Race Condition Detector (`racecheck`)
**Purpose:** Detects race conditions in CUDA kernels where multiple threads access the same memory location unsafely.

**What it finds:**
- Data races between threads in the same block
- Hazards involving shared memory
- Unsafe access patterns that could lead to undefined behavior

**Example command:**
```bash
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool racecheck ./gkeyll_exec -M -g -e 2 -s 10 | tee racecheck_test.log
```

**When to use:** When you have parallel CUDA kernels and suspect incorrect results due to race conditions.

### 3. Synchronization Checker (`synccheck`)
**Purpose:** Detects synchronization errors in CUDA applications.

**What it finds:**
- Improper use of `__syncthreads()`
- Deadlocks in CUDA kernels
- Invalid synchronization patterns
- Threads that don't participate in required synchronization

**Example command:**
```bash
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool synccheck ./gkeyll_exec -M -g -e 2 -s 10 | tee synccheck_test.log
```

**When to use:** When your kernels use `__syncthreads()` or other synchronization primitives and you're experiencing hangs or incorrect behavior.

## Key Points to Remember

- **Performance Impact:** All tools significantly slow down execution (10-50x slower)
- **Use with MPI:** The examples show how to run with 2 GPUs using MPI
- **Log Files:** Using `tee` saves output to a file while displaying on terminal
- **Run Sequentially:** Test with one tool at a time for clearer results
- **Start with memcheck:** Most common issues are memory-related, so start there
- **Alternative MPI launcher:** If using `mpirun` instead of `srun`, simply replace the command:
  ```bash
  mpirun -np 2 compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10 | tee memcheck_test.log
  ```

## Typical Workflow
1. Run `memcheck` first to catch memory issues
2. If memory is clean, run `racecheck` for parallel correctness
3. Use `synccheck` if you have synchronization primitives in your kernels

## Key Points to Remember

- **Performance Impact:** All tools significantly slow down execution (10-50x slower)
- **Use with MPI:** The examples show how to run with 2 GPUs using MPI
- **Log Files:** Using `tee` saves output to a file while displaying on terminal
- **Run Sequentially:** Test with one tool at a time for clearer results
- **Start with memcheck:** Most common issues are memory-related, so start there

## Platform-Specific Usage

### Perlmutter Cluster (NERSC)
On the Perlmutter supercomputer at NERSC, you'll need to load the appropriate modules and use specific Slurm configurations:

**Module loading:**
```bash
module load PrgEnv-gnu
module load cudatoolkit
```

**Interactive session:**
```bash
salloc -C gpu -q interactive -t 00:30:00 --ntasks=2 --gpus-per-task=1
```

**Example commands for Perlmutter:**
```bash
# Memory check
srun -n 2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10 | tee memcheck_perlmutter.log

# Race condition check
srun -n 2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool racecheck ./gkeyll_exec -M -g -e 2 -s 10 | tee racecheck_perlmutter.log

# Synchronization check
srun -n 2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool synccheck ./gkeyll_exec -M -g -e 2 -s 10 | tee synccheck_perlmutter.log
```

**Batch script example for Perlmutter:**
```bash
#!/bin/bash
#SBATCH -C gpu
#SBATCH -q regular
#SBATCH --ntasks=2
#SBATCH --gpus-per-task=1
#SBATCH --time=00:30:00
#SBATCH -A your_account

module load PrgEnv-gnu cudatoolkit

srun compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10
```

### Local Machines with OpenMPI/MPICH
For local machines or clusters using `mpirun` instead of `srun`:

**Example commands with mpirun:**
```bash
# Memory check
mpirun -np 2 compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10 | tee memcheck_local.log

# Race condition check
mpirun -np 2 compute-sanitizer --tool racecheck ./gkeyll_exec -M -g -e 2 -s 10 | tee racecheck_local.log

# Synchronization check
mpirun -np 2 compute-sanitizer --tool synccheck ./gkeyll_exec -M -g -e 2 -s 10 | tee synccheck_local.log
```

**With GPU binding (if supported):**
```bash
# Using CUDA_VISIBLE_DEVICES for GPU assignment
mpirun -np 2 -x CUDA_VISIBLE_DEVICES=0,1 compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 2 -s 10
```

**For single GPU debugging:**
```bash
# Single process, single GPU
compute-sanitizer --tool memcheck --leak-check full ./gkeyll_exec -M -g -e 1 -s 10 | tee memcheck_single.log
```

## Typical Workflow
1. Run `memcheck` first to catch memory issues
2. If memory is clean, run `racecheck` for parallel correctness
3. Use `synccheck` if you have synchronization primitives in your kernels

## Troubleshooting and Best Practices

### Common Issues
- **Out of memory:** Compute Sanitizer uses significant GPU memory. Reduce problem size or use fewer processes
- **Timeout on clusters:** Sanitizer runs are much slower - request longer walltime
- **MPI issues:** Some MPI implementations may have compatibility issues with compute-sanitizer

### Performance Tips
- **Start small:** Test with minimal grid sizes and short time steps first
- **Use minimal processes:** Start with 1-2 MPI ranks for initial debugging
- **Incremental testing:** Fix memory issues before checking for race conditions

### Environment Variables
```bash
# Reduce CUDA context creation overhead
export CUDA_LAUNCH_BLOCKING=1

# For debugging MPI+CUDA issues
export CUDA_VISIBLE_DEVICES=0,1,2,3

# Increase verbosity if needed
export COMPUTE_SANITIZER_OPTIONS="--print-level info"
```

### Output Interpretation
- **No output:** Usually means no errors detected (good!)
- **Memory errors:** Show exact line numbers and stack traces
- **Race conditions:** May show conflicting memory accesses
- **Sync errors:** Will indicate which threads failed to synchronize