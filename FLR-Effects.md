#### FLR effects using Padé approximants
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
    -\sum_s n_{s0}\frac{m_s}{B^2}\nabla^2_\perp\left[\frac{1}{1 - \rho_{s0}^2 \nabla^2_\perp}\phi\right] = \sum_s q_s \left[\frac{1}{1 - \frac{1}{2}\nabla \rho_s^2 \nabla_\perp} n_s^g\right], \qquad\textrm{(iv)}
```
where we used
```math
    \frac{q^2_s}{T_{s0}} \rho_{s0}^2 =\frac{q^2_s}{T_{s0}} \frac{v^2_{ts0}}{\Omega_{s0}^2} =\frac{q^2_s}{T_{s0}} \frac{T_{s0}}{m_s}\frac{m_s^2}{q_s^2B^2} =    \frac{m_s}{B^2}. \qquad\textrm{(v)}
```
More compactly, the Padé FLRi QNE writes,
```math
   -\nabla^2_\perp\hat\phi = \sum_i q_s \bar n_s^g, \qquad\textrm{(vi)}
```
which is of the same form as the original QNE, but with a modified potential, $\hat\phi$, and gyrocenter density, $\bar n_s^g$. 
[In the following we denote $\hat g := \Gamma_0 g$ and $\bar g := \Gamma_1 g$.]
The modified potential is linked the original one through the equation,
```math
   \hat\phi = \sum_s n_{s0}\frac{m_s}{B^2}\left[\frac{1}{1 - \rho_{s0}^2 \nabla^2_\perp}\right]\phi. \qquad\textrm{(vii)}
```
The modified gyrocenter ion density is given by the solution of the Helmholtz equation,
```math
    \left(1 - \frac{1}{2}\rho_{s0}^2 \nabla_\perp^2\right)\bar n_s^g = n_s^g, \qquad\textrm{(viii)}
```
which is separable for each species.
Finally, the Hamiltonian for the species $s$ reads,
```math
    H_s = \frac{1}{2} m_s v_\parallel^2 + \mu B + q_s \bar \phi, \qquad\textrm{(ix)}
```
where $\bar \phi$ is the modified potential defined by
```math
    \sum_s n_{s0}\frac{m_s}{B^2}\left[\frac{1}{1 - \frac{1}{2}\rho_{s0}^2 \nabla^2_\perp}\right]\bar\phi =\phi. \qquad\textrm{(x)}
```

#### Strategies to solve the FLR QNE for $\bar\phi$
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

##### Computing the modified potential $\hat\phi$ (easy)
Once we have the charge density, we can compute the modified potential $\hat\phi$ by solving the Poisson equation (vi) for the potential $\hat\phi$,
```math
    \hat\phi \leftarrow \texttt{solveHelmholtz}\left(a=0,~b=1,~c=\sum_s q_s \bar n_s^g \right). \qquad\textrm{(xv)}.
```

##### Retrieving the original potential $\phi$ (harder)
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
I chose this scary fraktur font because the operators $\mathfrak{A}$ and $\mathfrak{B}$ may be difficult to compute, e.g. for three species the operators are of order $\nabla^4_\perp$ for $\mathfrak{A}$ and $\nabla^6_\perp$ for $\mathfrak{B}$.
A strategy to solve this equation is to evaluate first $\mathfrak{B} \hat \phi$ and then invert $\mathfrak{A}$, which is a linear problem of the form
```math
    \mathcal{P}(\nabla_\perp^2) \phi = c, \qquad\textrm{(xxii)}
```
where $\mathcal{P}(\nabla_\perp^2)$ is a polynomial of the Laplacian operator of order $\nabla^{2(n_s-1)}_\perp$

##### Computing the gyro-potential $\bar\phi$ (easy)
Finally, we can compute the gyro-potential $\bar\phi$ by solving the Poisson equation (x), writing
```math
    \phi = \sum_s \frac{1}{\mathrm{A}'_s}\bar\phi, \qquad\textrm{(xxiii)}
```
with 
```math
    \mathrm{A}'_s =  (a_{s} - \frac{1}{2}b_{s} \nabla^2_\perp), \qquad\textrm{(xxiv)}
```
which yields
```math
    \mathfrak{B}' \bar\phi = \mathfrak{A}' \phi, \qquad\textrm{(xx)}
```
where we defined the operators
```math
    \qquad \mathfrak{A}' = \sum_s \prod_{r\neq s} \mathrm{A}'_r,\quad \mathfrak{B}' = \prod_s \mathrm{A}'_s. \qquad\textrm{(xxvi)}
```
This is again a linear problem of the form
```math
    \mathcal{P}'(\nabla_\perp^2) \bar\phi = c', \qquad\textrm{(xxvii)}
```
where $\mathcal{P}'(\nabla_\perp^2)$ is a polynomial of the Laplacian operator of order $\nabla^{2n_s}_\perp$.
