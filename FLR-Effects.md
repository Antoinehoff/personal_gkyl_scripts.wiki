At the lowest order, FLR effects are included in Gkeyll via the polarization term in the quasi-neutrality equation (QNE), i.e.
```math
   q_i n_i - en_e = q_i n_i^g + \nabla \cdot \left( \epsilon \nabla_\perp \phi \right)  - e n_e = 0
```
where $\epsilon=\sum_s m_s n_s/B^2$ is the permittivity, $n_i^g$ is the gyrocenter ion density, and $n_e$ is the electron density.
For now, Gkeyll considers a constant permittivity, $\epsilon =  \epsilon_0$, so that the QNE writes (~Boussinesq approximation),
```math
   -\epsilon_0 \nabla_\perp^2 \phi = q_i n_i^g  - e n_e,
```
where the densities are computed from the first moment of the distribution functions.

A hidden approximation is made in the QNE presented above. Gkeyll computes the gyrocenter ion density, $n_i^g$, from the first moment of the distribution function in guiding center coordinates, and uses it in the QNE, which is not strictly correct, as the QNE is valid at the particle position.
For the electron, we can assume that the electron density is uniform in the electron Larmor radius scale, hence $n_e \simeq n_e^g$, since we are considering fluctuations much larger than the electron Larmor radius.
However, a non-negligible error is made for the ions since Gkeyll aims to solve the GK equation for fluctuations larger or comparable to the ion Larmor radius.

#### FLR effects using Padé approximants
It is possible to include ion FLR effects to a higher order by considering Padé approximations of the Bessel functions that acts as a coordinate transformation operator from the gyrocenter to the particle position.
We write the finite Larmor radius (FLR) QNE as  [W. Dorland thesis eq. 2.4],
```math
   \sum_sq_sn_{s0} (1-\Gamma^s_0) \frac{q_s\phi}{T_s} = \sum_s q_s \Gamma^s_1n_s^g.
```
We now neglect electron FLR effects ($k_\perp \rho_e\ll 1$) and assume that the electron density is uniform in the electron Larmor radius scale, i.e. $n_e^g = n_e$, which yields $\Gamma^e_0 = \Gamma^e_1 = 1$ and $n_e^g = n_e$. 
The FLRi QNE writes now,
```math
   \sum_i q_i n_{i0} (1-\Gamma^i_0) \frac{q_i\phi}{T_i} = \sum_s q_i \Gamma^i_1n_i^g - e n_e.
```
We consider the two Padé approximants:
```math
    \Gamma^s_0 = \frac{1}{1 - \nabla \rho_s^2 \nabla_\perp}, \quad \Gamma^s_1 = \frac{1}{1 - \frac{1}{2}\nabla \rho_s^2 \nabla_\perp}.
```
Assuming a constant Larmor radius, $\rho_i=\rho_{i0}$, and background densities and temperature, we write the Padé approximants as,
```math
    1-\Gamma_0 = -\frac{\rho_{i0}^2 \nabla^2_\perp}{1 - \rho_{i0}^2 \nabla^2_\perp}.
```
Thus we write the Padé FLRi QNE as,
```math
    -\sum_i n_{i0}\frac{m_i}{B^2}\nabla^2_\perp\left[\frac{1}{1 - \rho_{i0}^2 \nabla^2_\perp}\phi\right] = -\sum_i q_i \left[\frac{1}{1 - \frac{1}{2}\nabla \rho_i^2 \nabla_\perp} n_i^g\right]  - e n_e,
```
where we used
```math
    \frac{q^2_i}{T_{i0}} \rho_{i0}^2 =\frac{q^2_i}{T_{i0}} \frac{v^2_{ti0}}{\Omega_{i0}^2} =\frac{q^2_i}{T_{i0}} \frac{T_{i0}}{m_i}\frac{m_i^2}{q_i^2B^2} =    \frac{m_i}{B^2}.
```
More compactly, the Padé FLRi QNE writes,
```math
   -\nabla^2_\perp\hat\phi = \sum_i q_i \bar n_i^g  - e n_e,
```
which is of the same form as the original QNE, but with a modified potential, $\hat\phi$, and gyrocenter ion density, $\bar n_i^g$. [In the following we note $\hat g = \Gamma_0 g$ and $\bar g = \Gamma_1 g$.]
The modified potential is linked the original one through the equation,
```math
   \hat\phi = \sum_i n_{i0}\frac{m_i}{B^2}\left[\frac{1}{1 - \rho_{i0}^2 \nabla^2_\perp}\right]\phi.
```
Retrieving the original potential $\phi$ from the modified one $\hat\phi$ is not trivial when considering multiple ion species.
More easily, the modified gyrocenter ion density is given by the solution of the Helmholtz equation,
```math
    \left(1 - \frac{1}{2}\rho_{i0}^2 \nabla_\perp^2\right)\bar n_i^g = n_i^g.
```

##### Single ion limit
We consider now only one ion species. In this case, the Padé FLR QNE writes,
```math
   -\nabla^2_\perp\hat\phi = q_i \bar n_i^g  - e n_e.
```
It is now easy to obtain the original potential $\phi$ from the modified one $\hat\phi$, which requires to evaluate, 
```math
   \phi = \frac{B^2}{m_i n_{i0}} \left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\hat\phi.
```
#### FLR QNE in Gkeyll

Gkeyll has the infrastructure to solve the inhomogeneous Helmholtz equation for $\psi$,
```math
     [- a - b \nabla_\perp^2 ] \psi= c,
```
which we write in pseudo-code as,
```math
    \psi \leftarrow \texttt{solveHelmholtz}(a, b, c).
```
Solving the Laplace equation (or Poisson equation) is a special case of the Helmholtz equation with $a=0$ and $b=\epsilon_0$, i.e.,
```math
    \phi \leftarrow \texttt{solveHelmholtz}(0, \epsilon_0, q_i n_i^g - e n_e),
```
for the long-wavelength limit.
At each RK stage, Gkeyll needs to compute the electrostatic potential $\phi$ from the current. distribution functions $f_s$.
Considering the PFLRi QNE presented above, we can summarize the steps to compute the electrostatic potential $\phi$ as follows:
1. Evaluate the gyrocenter ion density, and electron density,
```math
    n_i^g = \int dv^3 J f_i,\quad n_e = \int dv^3 J f_e.
```
2. Compute the modified gyrocenter ion density by solving its Helmholtz equation,
```math
    \bar n_i^g \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^2,~c=n_i^g\right).
```
3. Get the modified potential by solving the PFLRi QNE,
```math
    \hat\phi \leftarrow \texttt{solveHelmholtz}\left(a=0,~b=\epsilon_0\rho_{i0}^2,~c=q_i \bar n_i^g - e n_e\right).
```
4. Retrieve the original electrostatic potential by evaluating,
```math
   \phi \leftarrow \frac{B^2}{m_i n_{i0}}\left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\hat\phi.
```
5. Compute $\bar \phi$ from the potential $\phi$ as,
```math
    \bar \phi = \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^{2},~c=\phi\right).
```
which enters the Hamiltonian as the FLR corrected potential term, i.e.
```math
    H_s = \frac{1}{2} m_s v_\parallel^2 + \mu B + q_s \bar \phi.
```

#### Notes on current implementation (08/06/25)
In the current state of Gkeyll, the field is computed at each RK stage from the densities using the updater defined as [[L247](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L247)]
```c
f->deflated_fem_poisson = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
    app->local, f->global_sub_range, f->epsilon, 0, f->info.poisson_bcs, f->info.bias_plane_list, app->use_gpu);
```
or using the `gkyl_fem_poisson_perp_new` function. Using this updater performs step 1 and 3 above but seems to **skip step 2**, assuming $\bar n_i^g = n_i^g$. This may not be a problem, but it could be added.
At this stage (~3) we have
```math
    \phi = \texttt{solveHelmholtz}(0, \epsilon_0, q_i n_i^g - e n_e),
```

Next, the code uses an FLR operator, `flr_op`, defined as [[L439](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L439)]
```c
f->flr_op = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
    app->local, app->local, f->flr_rhoSq_sum, f->flr_kSq, flr_bc, NULL, app->use_gpu);
```
to solve a new Helmholtz problem with $a=-1$ [[L423](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L423)] and $b=\sum_s \rho_s^2$ [[L416](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L416)]. The `flr_op` updater is used line [[L616](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L616)] solving the equation
```math
    \left(1 - \sum_s \rho_s^2 \nabla_\perp^2\right) \varphi = \phi,
```
for $\varphi$. It is unclear to me what $\varphi$ represents. I think we should instead perform step 4 above, i.e. evaluate
```math
   \phi \leftarrow \frac{B^2}{m_i n_{i0}}\left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\phi.
```
to perform step 4 above.

Finally, we should compute $\bar \phi$ using an updater similar to the one used for $\phi$ but with $a=-1$ and $b=\frac{1}{2}\rho_{i0}^2$, i.e.
```c
    f->flr_op = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
      app->local, app->local, 1, f->flr_kSq, flr_bc, NULL, app->use_gpu);
```
to solve the equation
```math
    \left(1 - \frac{1}{2}\rho_{i0}^2 \nabla_\perp^2\right) \bar \phi = \phi,
```
for $\bar \phi$. Then this $\bar \phi$ should be used in the surface term computation [e.g. [L2508](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gyrokinetic.c#L2507)], i.e.
```c
gkyl_dg_calc_gyrokinetic_vars_alpha_surf(s->calc_gk_vars, 
    &app->local, &s->local, &s->local_ext, app->field->phi_smooth,
    s->alpha_surf, s->sgn_alpha_surf, s->const_sgn_alpha);
```
which can be done if `phi_smooth` contains the modified potential $\bar \phi$ instead of the original one $\phi$.
This would perform step 5 above.