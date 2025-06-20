# Gkeyll Electromagnetic Module

This page describes the implementation of electromagnetic effects in Gkeyll through the integration of magnetic vector potential fluctuations in the gyrokinetic equations.

## Overview

The electromagnetic (EM) module in `gkylzero` extends the electrostatic gyrokinetic model by including perpendicular magnetic field fluctuations through the parallel component of the magnetic vector potential, A_∥.

## Electromagnetic Gyrokinetic Equation

Following Noah Mandel's thesis, the EM gyrokinetic equation is:

```math
∂(Jf_s)/∂t + ∇·(Ṙ Jf_s) + ∂(v̇_∥ Jf_s)/∂v_∥ - ∂((q_s/m_s)Ȧ_∥ Jf_s)/∂v_∥ = J(C_s + S)
```

Where:
- **f_s**: Distribution function of species s
- **q_s, m_s**: Charge and mass of species s
- **J**: Gyrocenter Jacobian
- **Ṙ**: Advection velocity
- **v̇_∥**: Parallel acceleration
- **C_s**: Collision operator
- **S**: Source terms

## Field Equations

### Ampère's Law (Parallel Component)

```math
-∇_⊥² A_∥ = μ₀ Σ_s q_s ∫ dv³ v_∥ Jf_s
```

Where μ₀ is the magnetic permeability.

### Ohm's Law (Time Evolution)

```math
-∇_⊥² Ȧ_∥ = μ₀ Σ_s q_s ∫ dv³ v_∥ ∂(Jf_s)/∂t
```

### Combined Evolution Equation

Substituting the gyrokinetic equation into Ohm's law:

```math
(-∇_⊥² + μ₀ Σ_s (q_s²/m_s)n_s) Ȧ_∥ = μ₀ Σ_s q_s [-∇·(Ṙ u_∥s) + a_∥s + a_∥Cs]
```

Where:
- $u_∥s = ∫ dv_∥ v_∥ Jf_s$: Parallel fluid velocity
- $a_∥s = ∫ dv_∥ v̇_∥ Jf_s$: Parallel acceleration moment
- $a_∥Cs = ∫ dv_∥ J(C_s + S)$: Collision and source contributions

---

### Navigation

[Home](Home.md) | [Finite Width Limiter](Finite-Width-Limiter.md) | [Small Derivations](Small-Derivations.md)

---

*Part of the [Gkeyll Theory and Analysis](Home.md) documentation*
