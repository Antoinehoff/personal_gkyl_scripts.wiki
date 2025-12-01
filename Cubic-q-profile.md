This document outlines the derivation of a robust, analytical cubic q-profile suitable for a wide range of tokamak geometries.

#### Motivation & Problem
Standard magnetic safety factor models present challenges for realistic plasma simulations:
1.  **Quadratic profiles are insufficient:** As shown in the TCV case below, analytical quadratic profiles often fail to match the high magnetic shear observed in the scrape-off layer (SOL).
2.  **Simple cubic fits are not robust:** A direct cubic polynomial fit to experimental data can be unreliable. It may behave erratically when evaluated outside its original fitting interval, making it unsuitable for geometry scans where the radial range can vary significantly.

<img width="609" height="299" alt="image" src="https://github.com/user-attachments/assets/d148a96e-2467-4195-aab2-a340f62d9432" />

_This plot illustrates the limitations of the quadratic model in capturing the high magnetic shear in the scrape-off layer (SOL). The solid lines represent the interval between the magnetic axis and the vessel wall in a NT TCV discharge. The blue line is the fit to the experimental q-profile obtained in a sub region of the domain (1<R<1.2). The orange line is a analytical quadratic profile imposing $q_{axis}=1$, $\hat s_{axis}=0$ and $q_{lcfs}= q^{exp}_{lcfs}$. the green line is an analytical cubic profile imposing $q_{axis}=1$, $\hat s_{axis}=0$ and $q_{lcfs}= q^{exp}_{lcfs}$ and $\hat s_{lcfs}= \hat s^{exp}_{lcfs}$._

The following sections analyze the limitations of the quadratic model and develop a new cubic analytical q-profile that addresses these issues by providing the necessary flexibility in the edge shear while remaining robust across different geometries.

##### Example quadratic derivation
The quadratic case is obtain by solving for a parabola that matches the following boundary conditions:
1. at $r=0$, $q(0) = q_{axis}$, axis safety factor,
2. at $r=a$, $q(a) = q_{lcfs}$, last closed flux surface safety factor,
3. at $r=0$, $\hat s(0) = 0.0$, vanishing magnetic shear at the axis.

Given the quadratic form
```math
q(r) = c_2 r^2 + c_1 r + c_0,
```
the normalized magnetic shear is given by
```math
\hat s(r) = \frac{r}{q} \frac{dq}{dr} = \frac{r}{c_2 r^2 + c_1 r + c_0} (2 c_2 r + c_1).
```
Applying the boundary conditions, we find
- From condition 1: $c_0 = q_{axis}$,
- From condition 3: $c_1 = 0$,
- From condition 2: $c_2 = \frac{q_{lcfs} - q_{axis}}{a^2}$.

Thus, the quadratic q profile is given by
```math
q(\rho) = \left(q_{lcfs} - q_{axis}\right) \rho^2 + q_{axis},
```
and the shear
```math
\hat s(\rho) = \frac{2 \Delta q \rho^2}{q_{axis} + \Delta q \rho^2} = \frac{2 \Delta q}{q_{axis}/\rho^2 + \Delta q},
```
where $\rho = r/a$ is the normalized minor radius and $\Delta q = q_{lcfs} - q_{axis}$.
The quadratic model has the following properties:
- $\hat s(\rho) \geq 0$, the shear is always positive,
- $0 \leq \hat s(\rho) \leq 2$, the shear is bounded.

The second property is limiting the validity of this model when considering tokamak boundary, since typical values of the shear at the edge can be larger than 2. This motivates the cubic model derived next.

### Cubic derivation
For the cubic case, we want to solve for a cubic polynomial that matches the following boundary conditions:
1. at $r=0$, $q(0) = q_{axis}$, axis safety factor,
2. at $r=a$, $q(a) = q_{lcfs}$, last closed flux surface safety factor,
3. at $r=0$, $\hat s(0) = 0.0$, vanishing magnetic shear at the axis,
4. at $r=a$, $\hat s(a) = \hat s_{lcfs}$, specified magnetic shear at the last closed flux surface.
Given the cubic form
```math
q(\rho) = c_3 \rho^3 + c_2 \rho^2 + c_1 \rho + c_0,
```
the normalized magnetic shear is given by
```math
\hat s(\rho) = \frac{\rho}{q} \frac{dq}{d\rho} = \frac{\rho}{c_3 \rho^3 + c_2 \rho^2 + c_1 \rho + c_0} (3 c_3 \rho^2 + 2 c_2 \rho + c_1).
```
Applying the boundary conditions, we find
- From condition 1: $c_0 = q_{axis}$,
- From condition 3: $c_1 = 0$,
- From condition 2: $c_2 + c_3 = q_{lcfs} - q_{axis}$ [A],
- From condition 4: $3 c_3 + 2 c_2 - \hat s_{lcfs} q_{lcfs} = 0$ [B].
Solving the system of equations [A] and [B], we find
```math
q(\rho) = \left[\alpha - 2 \Delta q\right] \rho^3 + \left[3 \Delta q - \alpha\right] \rho^2 + q_{axis},
```
and the shear
```math
\hat s(\rho) = \frac{\rho}{q(\rho)} \left[3 \left(\alpha - 2 \Delta q\right) \rho^2 + 2 \left(3 \Delta q - \alpha\right) \rho\right],
```
where $\Delta q = q_{lcfs} - q_{axis}$, $\alpha = \hat s_{lcfs} q_{lcfs}$, and $\rho = r/a$ is the normalized minor radius.
##### Properties and limitations
This cubic model allows for a higher shear at the boundary but has two limitations.
First, the shear value is not bounded anymore but will always converge towards 3 for $\rho \to \infty$ and 0 for $\rho \to 0$.
Second, a negative shear value region can emerge close to the axis as soon as we impose $\hat s_{lcfs} > 3$. This is seen by looking for the roots of the shear expression, which are given by $\rho=0$ and
```math
\rho_1 = \frac{2\alpha - 6 \Delta q}{3 \alpha - 6 \Delta q}.
```
This root can be avoided if $\rho_1 \leq 0$ which gives $\alpha \geq 3\Delta q$ and $\alpha \leq 2\Delta q$.
The condition for non-negative shear for $\rho \in [0,1]$ is thus
```math
2\Delta q \leq \alpha \leq 3\Delta q,
```
which also writes as
```math
\frac{1}{3} \hat s_{lcfs} \leq 1 - \frac{q_{axis}}{q_{lcfs}} \leq \frac{1}{2} \hat s_{lcfs}.
```
We can manipulate this expression to have a condition on the normalized shear at LCFS:
```math
\frac{2\Delta q}{q_{lcfs}} \leq \hat s_{lcfs} \leq \frac{3\Delta q}{q_{lcfs}}.
```
We can plot to visualize the allowed range for $\hat s_{lcfs}$ given specific values of $q_{axis}$ (usually close to 1) and $q_{lcfs}$
<img width="393" height="265" alt="Screenshot 2025-12-01 at 10 34 07 AM" src="https://github.com/user-attachments/assets/497de739-99cc-4289-acf7-9132a97a7d97" />
We note that this region is not sensitive to $q_{axis}$ close to 1.

<details>
<summary>Mathematica code</summary>

```mathematica
Manipulate[
  RegionPlot[
    {2 (1 - qaxis/qlcfs) <= slcfs <= 3 (1 - qaxis/qlcfs), qlcfs > qaxis},
    {qlcfs, qaxis, 10},
    {slcfs, 0, 3},
    FrameLabel -> {"q_lcfs", "s_lcfs"},
    PlotLabel -> "Allowed region for s_lcfs with no negative shear",
    PlotLegends -> {"No negative shear"}
  ],
  {{qaxis, 1.1, "q_axis"}, 1.01, 1.2, 0.01, Appearance -> "Labeled"}
]
```

</details>

