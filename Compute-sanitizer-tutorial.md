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
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool memcheck --leak-check full ./my_program -M -g -e 2 -s 10 | tee memcheck_test.log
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
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool racecheck ./my_program -M -g -e 2 -s 10 | tee racecheck_test.log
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
srun -N 1 --ntasks=2 --gpus-per-task=1 --gpu-bind=closest compute-sanitizer --tool synccheck ./my_program -M -g -e 2 -s 10 | tee synccheck_test.log
```

**When to use:** When your kernels use `__syncthreads()` or other synchronization primitives and you're experiencing hangs or incorrect behavior.

## Key Points to Remember

- **Performance Impact:** All tools significantly slow down execution (10-50x slower)
- **Use with MPI:** The examples show how to run with 2 GPUs using MPI
- **Log Files:** Using `tee` saves output to a file while displaying on terminal
- **Run Sequentially:** Test with one tool at a time for clearer results
- **Start with memcheck:** Most common issues are memory-related, so start there

## Typical Workflow
1. Run `memcheck` first to catch memory issues
2. If memory is clean, run `racecheck` for parallel correctness
3. Use `synccheck` if you have synchronization primitives in your kernels