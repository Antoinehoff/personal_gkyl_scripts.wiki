## FLR effects using Padé approximants
It is possible to include ion FLR effects to a higher order by considering Padé approximations of the Bessel functions that acts as a coordinate transformation operator from the gyrocenter to the particle position.
Gkeyll considers the finite Larmor radius (FLR) QNE as  [W. Dorland thesis eq. 2.4],
```math
   \sum_sq_sn_{s0} (1-\Gamma^s_0) \frac{q_s\phi}{T_s} = \sum_s q_s \Gamma^s_1n_s^g. \qquad\textrm{(i)}
```
We can neglect FLR effects ($k_\perp \rho_e\ll 1$) but Gkeyll aims to treat every species in the same manner.
However we assume background values for density and temperature appearing in (i) such that they commute with the operator $\nabla_\perp$.
We consider now the two Padé approximants for the FLR operators,
```math
    \Gamma^s_0 = \frac{1}{1 - \nabla \rho_s^2 \nabla_\perp}, \quad \Gamma^s_1 = \frac{1}{1 - \frac{1}{2}\nabla \rho_s^2 \nabla_\perp}. \qquad\textrm{(ii)}
```
Assuming a constant Larmor radius, $\rho_i=\rho_{i0}$, we write the Padé approximants as,
```math
    1-\Gamma^s_0 = -\frac{\rho_{s0}^2 \nabla^2_\perp}{1 - \rho_{s0}^2 \nabla^2_\perp}. \qquad\textrm{(iii)}
```
The Padé version of the FLR QNE (i) reads,
```math
    -\sum_s \epsilon_{0s}\nabla^2_\perp\left[\frac{1}{1 - \rho_{s0}^2 \nabla^2_\perp}\right]\phi = \sum_s q_s \left[\frac{1}{1 - \frac{1}{2} \rho_{s0}^2 \nabla^2_\perp} \right]n_s^g, \qquad\textrm{(iv)}
```
where we used
```math
    \frac{q^2_s}{T_{s0}} \rho_{s0}^2 =\frac{q^2_s}{T_{s0}} \frac{v^2_{ts0}}{\Omega_{s0}^2} =\frac{q^2_s}{T_{s0}} \frac{T_{s0}}{m_s}\frac{m_s^2}{q_s^2B^2} =    \frac{m_s}{B^2} = \frac{\epsilon_{0s}}{n_{s0}}. \qquad\textrm{(v)}
```
More compactly, the Padé FLR QNE (iv) writes,
```math
   -\nabla^2_\perp\hat\phi = \sum_s q_s \bar n_s^g, \qquad\textrm{(vi)}
```
which is of the same form as the original QNE, but with a modified potential, $\hat\phi$, and gyrocenter density, $\bar n_s^g$. 
The modified gyrocenter ion density is given by the solution of the Helmholtz equation,
```math
    \left(1 - \frac{1}{2}\rho_{s0}^2 \nabla_\perp^2\right)\bar n_s^g = n_s^g, \qquad\textrm{(viii)}
```
The modified potential is linked to the original potential $\phi$ through the equation,
```math
   \sum_s \epsilon_{0s}\left[\frac{1}{1 - \rho_{s0}^2 \nabla^2_\perp}\right]\phi = \hat\phi. \qquad\textrm{(vii)}
```
which is separable for each species.
Finally, the Hamiltonian for the species $s$ reads,
```math
    H_s = \frac{1}{2} m_s v_\parallel^2 + \mu B + q_s \bar \phi_s, \qquad\textrm{(ix)}
```
where $\bar \phi_s=\Gamma^s_1\phi$ is the modified potential, which can be obtained solving,
```math
    \left[1 - \frac{1}{2}\rho_{s0}^2 \nabla^2_\perp\right]\bar\phi_s =\phi. \qquad\textrm{(x)}
```

### Strategies to solve the FLR QNE for $\bar\phi$
Gkeyll has the infrastructure to solve the inhomogeneous Helmholtz equation for $\psi$,
```math
     [- a - b \nabla_\perp^2 ] \psi= c, \qquad\textrm{(xi)}
```
which we write in pseudo-code as,
```math
    \psi \leftarrow \texttt{solveHelmholtz}(a, b, c). \qquad\textrm{(xii)}
```
##### Getting the charge density (easy)
Knowing the current distribution functions $f_s$, we can compute the gyrocenter density as,
```math
    n_s^g = \int dv^3 J f_s, \quad\textrm{(xiii)}
```
where $J$ is the Jacobian of the coordinate transformation from particle to gyrocenter coordinates.
Then, we can compute the modified gyrocenter ion density $\bar n_i^g$ by solving the Helmholtz equation (viii), 
```math
    n_s^g \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{s0}^2,~c=n_s^g\right). \qquad\textrm{(xiv)}
```
for each species $s$. This is a linear problem separable by species and should not pose any problem to solve.

##### Computing the modified potential $\hat\phi$
Once we have the charge density, we can compute the modified potential $\hat\phi$ by solving the Poisson equation (vi) for the potential $\hat\phi$,
```math
    \hat\phi \leftarrow \texttt{solveHelmholtz}\left(a=0,~b=1,~c=\sum_s q_s \bar n_s^g \right). \qquad\textrm{(xv)}.
```

##### Retrieving the original potential $\phi$
*This part is tricky and may require some approximations depending on the number of species considered.*

<details>
<summary>General method: sum of inverted operators (hard)</summary>

The original potential $\phi$ is related to the modified potential $\hat\phi$ through the equation (vii), which can be written as
```math
    \hat\phi = \sum_s \frac{1}{\mathrm{A}_s}\phi, \qquad\textrm{(xvi)}
```
where we introduced the operator
```math
    \mathrm{A}_s =  (a_{s} - b_{s} \nabla^2_\perp), \qquad\textrm{(xvii)}
```
with $a_{s} = B^2/m_sn_{s0}$ and $b_{s} = a_{s}\rho_{s0}^2  \left(= T_{s0}/q_s^2 n_{s0}\right)$.
The issue here is that we have to deal with a sum of inverted operators, which is not straightforward.
One way to proceed is to express the sum of the inverse following the identity
$1/a + 1/b + 1/b = (bc + ac + ab)/abc$, which writes in general form as
```math
    \sum_s \frac{1}{a_s} = \frac{\sum_s\prod_{r\neq s} a_r}{\prod_s a_s}. \qquad\textrm{(xviii)}
```
We can now rewrite (xvi) as
```math
    \hat\phi = \frac{\sum_s \prod_{r\neq s} \mathrm{A}_r}{\prod_s \mathrm{A}_s} \phi. \qquad\textrm{(xix)},
```
which is equivalent to solve
```math
    \mathfrak{A} \phi = \mathfrak{B} \hat\phi, \qquad\textrm{(xx)}
```
where we defined the operators
```math
    \qquad \mathfrak{A} = \sum_s \prod_{r\neq s} \mathrm{A}_r,\quad \mathfrak{B} = \prod_s \mathrm{A}_s. \qquad\textrm{(xxi)}
```
The operators $\mathfrak{A}$ and $\mathfrak{B}$ may be difficult to compute, e.g. for three species the operators are of order $\nabla^4_\perp$ for $\mathfrak{A}$ and $\nabla^6_\perp$ for $\mathfrak{B}$. A brute force strategy to solve this equation is to evaluate first $\mathfrak{B} \hat \phi$ and then invert $\mathfrak{A}$, which is a linear problem of the form
```math
    \mathcal{P}(\nabla_\perp^2) \phi = c, \qquad\textrm{(xxii)}
```
where $\mathcal{P}(\nabla_\perp^2)$ is a polynomial of the Laplacian operator of order $\nabla^{2(N_s-1)}_\perp$. We don't want to do that.
</details>

The problem is much more affordable if we assume that all ions have similar mass and temperature, and neglect the electron contribution, we have $\mathrm{A}_s = \mathrm{A}_i$ and the same $\epsilon_{0i}$ for all ions, and $\mathrm{A}_e \approx a_e\ll A_i$, which reduces the problem to
```math
    \hat\phi \approx \frac{N_i}{\mathrm{A}_i}\phi, \qquad\textrm{(xxiii)},
```
with $N_i=N_s-1$ the number of ion species.
We can then retrieve the original potential $\phi$ by applying the operator $\mathrm{A}_i/N_i$ to $\hat\phi$,
```math
     \phi\approx \frac{B^2}{N_in_{i0}m_i}(1-\rho_i^2\nabla_\perp^2)\hat\phi. \qquad\textrm{(xxiv)}
```
Note the division by the number of ion species $N_i$ here.

##### Computing the gyro-potential $\bar\phi_s$ (easy)
Finally, we can compute the gyro-potentials $\bar\phi_s$ by solving the Poisson equation (x),
```math
    \bar\phi_s \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{s0}^2,~c=\phi\right). \qquad\textrm{(xxv)}
```

### Summary of the algorithm
1. Compute the gyrocenter densities $n_s^g$ from the distribution functions $f_s$ using (xiii).
```math
    n_s^g \leftarrow \int dv^3 J f_s
```
2. Compute the modified gyrocenter densities $\bar n_s^g$ by solving the Helmholtz equation (xiv).
```math
n_s^g \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{s0}^2,~c=n_s^g\right)
```
3. Compute the modified potential $\hat\phi$ by solving the Poisson equation (xv). Note that here we do not neglect the electron contribution to the polarization density (this is how Gkeyll does for now).
Note: one could set $b=1$ and put a more accurate $\epsilon_{0s}$ factor in the next step.
```math
    \hat\phi \leftarrow \texttt{solveHelmholtz}\left(a=0,~b=\sum_s\epsilon_{0s},~c=\sum_s q_s \bar n_s^g \right)
```
4. Compute the original potential $\phi$ assuming similar ions and neglecting electrons by applying a diffusion operator (xxiv). We divide by the number of ions to compensate for the sum of polarization density that are assumed similar.
```math
    \phi \leftarrow \frac{1}{N_i}\times\left(\hat\phi-\rho_i^2\nabla_\perp^2\hat\phi\right)
```
5. Update the Hamiltonian using the gyro-potential $\phi_s$ obtained by solving the Helmhotlz equation (xxv).
```math
    \bar\phi_s \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{s0}^2,~c=\phi\right)
```

### Implementation in Gkeyll
The current implementation of the QNE (i) in Gkeyll assumes $\Gamma^s_1=1$ and $1-\Gamma^s_0 = -\rho_{s0}^2 \nabla^2_\perp$.
The required infrastructure to solve the Helmholtz equation is already implemented in Gkeyll and can be reused to implement the Padé FLR QNE (iv).
