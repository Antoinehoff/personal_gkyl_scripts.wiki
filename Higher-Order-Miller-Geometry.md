# Higher Order Miller Geometry

This page describes higher order corrections to the Miller equilibrium geometry used in gyrokinetic simulations, providing enhanced geometric fidelity for tokamak modeling.

## Overview

The higher order Miller geometry extends the standard Miller parametrization by including additional terms that account for more complex flux surface shapes, improving the accuracy of tokamak equilibrium representation.

## Geometric Parametrization

### Enhanced R and Z Coordinates

The higher order Miller geometry is defined as:

**Major radius R(r,θ):**
```
R(r,θ) = R₀ + r cos(θ) + 
         r(κ⁻¹-1)/(κ⁻¹+1) × [q(r)s(r)+6qₐ]/[qₛs(a₀)+6qₐ] cos(θ) + 
         δr²/(4a₀) × [q(r)s(r)+4qₐ]/[qₛs(a₀)+4qₐ] cos(2θ)
```

**Vertical coordinate Z(r,θ):**
```
Z(r,θ) = r sin(θ) - 
         r(κ⁻¹-1)/(κ⁻¹+1) × [q(r)s(r)+6qₐ]/[qₛs(a₀)+6qₐ] sin(θ) -
         δr²/(4a₀) × [q(r)s(r)+4qₐ]/[qₛs(a₀)+4qₐ] sin(2θ)
```

### Parameter Definitions

- **R₀**: Major radius of magnetic axis
- **r**: Minor radius coordinate
- **θ**: Poloidal angle
- **κ**: Elongation parameter
- **δ**: Triangularity parameter
- **qₐ**: Safety factor at magnetic axis
- **qₛ**: Safety factor at separatrix
- **a₀**: Minor radius at outboard midplane
- **q(r)**: Safety factor profile
- **s(r)**: Magnetic shear profile

## Safety Factor and Shear Profiles

### Quadratic Safety Factor Profile

```
q(r) = qₐ + (qₛ - qₐ)(r/a_mid)²
```

This provides a realistic q-profile that increases quadratically from axis to edge.

### Magnetic Shear Profile

```
s(r) = (r/q(r)) × dq/dr = 2(qₛ - qₐ)/q(r) × (r/a_mid)²
```

The shear quantifies the rate of change of field line pitch with radius.

## Geometric Derivatives

### Radial Derivatives

**∂R/∂r:**
```
∂R/∂r = cos(θ) + 
        (κ⁻¹-1)/(κ⁻¹+1) × [q'(r)s(r)+q(r)s'(r)]/[qₛs(a₀)+6qₐ] cos(θ) + 
        δr/(2a₀) × [q'(r)s(r)+q(r)s'(r)]/[qₛs(a₀)+4qₐ] cos(2θ)
```

**∂Z/∂r:**
```
∂Z/∂r = sin(θ) - 
        (κ⁻¹-1)/(κ⁻¹+1) × [q'(r)s(r)+q(r)s'(r)]/[qₛs(a₀)+6qₐ] sin(θ) - 
        δr/(2a₀) × [q'(r)s(r)+q(r)s'(r)]/[qₛs(a₀)+4qₐ] sin(2θ)
```

### Poloidal Derivatives

**∂R/∂θ:**
```
∂R/∂θ = -r sin(θ) - 
         r(κ⁻¹-1)/(κ⁻¹+1) × [q(r)s(r)+6qₐ]/[qₛs(a₀)+6qₐ] sin(θ) - 
         δr²[q(r)s(r)+4qₐ]/[2a₀(qₛs(a₀)+4qₐ)] sin(2θ)
```

**∂Z/∂θ:**
```
∂Z/∂θ = r cos(θ) - 
         r(κ⁻¹-1)/(κ⁻¹+1) × [q(r)s(r)+6qₐ]/[qₛs(a₀)+6qₐ] cos(θ) - 
         δr²[q(r)s(r)+4qₐ]/[2a₀(qₛs(a₀)+4qₐ)] cos(2θ)
```

---

### Navigation

[Home](Home.md) | [Quantities of Interest](Quantities-of-Interest.md) | [SSFG-TSBC Implementation](SSFG-TSBC-Implementation.md)

---

*Part of the [Gkeyll Theory and Analysis](Home.md) documentation*
