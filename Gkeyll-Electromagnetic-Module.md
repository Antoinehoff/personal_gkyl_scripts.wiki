The electromagnetic (EM) module in `gkylzero` extends the electrostatic gyrokinetic model by including perpendicular magnetic field fluctuations through the parallel component of the magnetic vector potential, $A_\parallel$.

#### Electromagnetic Gyrokinetic Equation

Following Noah Mandell's thesis, the EM gyrokinetic equation writes in conservative form,

```math
\frac{\partial}{\partial t}(J f_s)
+ \nabla\!\cdot\!\big(\dot{\mathbf R}\, J f_s\big)
+ \frac{\partial }{\partial v_\parallel}\big(\dot v_\parallel J f_s\big)
- \frac{\partial }{\partial v_\parallel}\big( \tfrac{q_s}{m_s}\dot A_\parallel\, J f_s \big)
= J (C_s + S),
```

Where:
- $f_s$: Distribution function of species s
- $q_s$, $m_s$: Charge and mass of species s
- $J$: Gyrocenter Jacobian
- $\dot R$: Advection velocity
- $\dot v_\parallel$: Parallel acceleration
- $C_s$: Collision operator
- $S$: Source terms

#### Field Equations

###### Quasineutrality Equation

```math
-\nabla\!\cdot\!\big(\sum_s\frac{m_sn_{s0}^2}{B^2}\nabla_\perp \phi\big) = \sum_s q_s \int d^3v\, Jf_s
```
Where $n_{s0}$ is the background density and $B$ is the magnetic field strength.

###### Ampère's Law (Parallel Component)

```math
-\nabla_\perp^2 A_\parallel = \mu_0 \sum_s q_s \int d^3v\, v_\parallel Jf_s
```
Where μ₀ is the magnetic permeability.

###### Ohm's Law (Time Evolution)

```math
-\nabla_\perp^2 \dot A_\parallel = \mu_0 \sum_s q_s \int d^3v\, v_\parallel \frac{\partial (J f_s)}{\partial t}
```

###### Combined Evolution Equation

Substituting the gyrokinetic equation into Ohm's law,

```math
(-\nabla_\perp^2 + \mu_0 \sum_s \frac{q_s^2}{m_s} n_s) \dot A_\parallel = \mu_0 \sum_s q_s \int v_\parallel \mathcal{\dot F}d^3 v
```

Where $\mathcal{\dot F}$ represents the evolution terms --- i.e. the characteristics, sources and collision terms --- of the electrostatic GK equation.
```math
\mathcal{\dot F} = \frac{\partial}{\partial t}(J f_s) + \frac{\partial }{\partial v_\parallel}\big( \tfrac{q_s}{m_s}\dot A_\parallel\, J f_s \big),
```
