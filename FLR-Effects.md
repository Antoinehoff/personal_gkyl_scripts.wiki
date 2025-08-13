At the lowest order, FLR effects are included in Gkeyll via the polarization term in the quasi-neutrality equation (QNE), i.e.
\[
   q_i n_i - en_e = q_i n_i^g + \nabla \cdot \left( \epsilon \nabla_\perp \phi \right)  - e n_e = 0
\]
where $\epsilon=\sum_s m_s n_s/B^2$ is the permittivity, $n_i^g$ is the gyrocenter ion density, and $n_e$ is the electron density.
For now, Gkeyll considers a constant permittivity, $\epsilon =  \epsilon_0$, so that the QNE writes (~Boussinesq approximation),
\[
   -\epsilon_0 \nabla_\perp^2 \phi = q_i n_i^g  - e n_e,
\]
where the densities are computed from the first moment of the distribution functions.

A hidden approximation is made in the QNE presented above. Gkeyll computes the gyrocenter ion density, $n_i^g$, from the first moment of the distribution function in guiding center coordinates, and uses it in the QNE, which is not strictly correct, as the QNE is valid at the particle position.
For the electron, we can assume that the electron density is uniform in the electron Larmor radius scale, hence $n_e \simeq n_e^g$, since we are considering fluctuations much larger than the electron Larmor radius.
However, a non-negligible error is made for the ions since Gkeyll aims to solve the GK equation for fluctuations larger or comparable to the ion Larmor radius.

#### FLR effects using Padé approximants
It is possible to include ion FLR effects to a higher order by considering Padé approximations of the Bessel functions that acts as a coordinate transformation operator from the gyrocenter to the particle position.
We write the finite Larmor radius (FLR) QNE as,
\[
   \sum_sq_sn_{s0} (1-\Gamma^s_0) \frac{q_s\phi}{T_s} = \sum_s q_s \Gamma^s_1n_s^g.
\]
We now neglect electron FLR effects ($k_\perp \rho_e\ll 1$) and assume that the electron density is uniform in the electron Larmor radius scale, i.e. $n_e^g = n_e$, which yields $\Gamma^e_0 = \Gamma^e_1 = 1$ and $n_e^g = n_e$. 
The FLRi QNE writes now,
\[
   \sum_i q_i n_{i0} (1-\Gamma^i_0) \frac{q_i\phi}{T_i} = \sum_s q_i \Gamma^i_1n_i^g - e n_e.
\]
We consider the two Padé approximants:
\[
    \Gamma^s_0 = \frac{1}{1 - \nabla \rho_s^2 \nabla_\perp}, \quad \Gamma^s_1 = \frac{1}{1 - \frac{1}{2}\nabla \rho_s^2 \nabla_\perp}.
\]
Assuming a constant Larmor radius, $\rho_i=\rho_{i0}$, and background densities and temperature, we write the Padé approximants as,
\[
    1-\Gamma_0 = -\frac{\rho_{i0}^2 \nabla^2_\perp}{1 - \rho_{i0}^2 \nabla^2_\perp}.
\]
Thus we write the Padé FLRi QNE as,
\[
    -\sum_i n_{i0}\frac{m_i}{B^2}\nabla^2_\perp\left[\frac{1}{1 - \rho_{i0}^2 \nabla^2_\perp}\phi\right] = -\sum_i q_i \left[\frac{1}{1 - \frac{1}{2}\nabla \rho_i^2 \nabla_\perp} n_i^g\right]  - e n_e,
\]
where we used
\[
    \frac{q^2_i}{T_{i0}} \rho_{i0}^2 =\frac{q^2_i}{T_{i0}} \frac{v^2_{ti0}}{\Omega_{i0}^2} =\frac{q^2_i}{T_{i0}} \frac{T_{i0}}{m_i}\frac{m_i^2}{q_i^2B^2} =    \frac{m_i}{B^2}.
\]
More compactly, the Padé FLRi QNE writes,
\[
   -\nabla^2_\perp\hat\phi = \sum_i q_i \tilde n_i^g  - e n_e,
\]
which is of the same form as the original QNE, but with a modified potential, $\hat\phi$, and gyrocenter ion density, $\tilde n_i^g$. [In the following we note $\hat g = \Gamma_0 g$ and $\tilde g = \Gamma_1 g$.]
The modified potential is linked the original one through the equation,
\[
   \hat\phi = \sum_i n_{i0}\frac{m_i}{B^2}\left[\frac{1}{1 - \rho_{i0}^2 \nabla^2_\perp}\phi\right].
\]
More easily, the modified gyrocenter ion density is given by the solution of the equation,
\[
    \left(1 - \frac{1}{2}\rho_{i0}^2 \nabla_\perp^2\right)\tilde n_i^g = n_i^g.
\]

##### Single ion limit
We consider now only one ion species, and we drop the index $i$ in the equations above. The Padé FLR QNE writes,
\[
   -\nabla^2_\perp\hat\phi = q_i \tilde n_i^g  - e n_e.
\]
In this case, it is easy to obtain the original potential $\phi$ from the modified one $\hat\phi$ as, 
\[
   \phi = \frac{B^2}{m_i n_{i0}} \left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\hat\phi.
\]
#### FLR QNE in Gkeyll

Gkeyll has the infrastructure to solve the inhomogeneous Helmholtz equation,
\[
     [- a - b \nabla_\perp^2 ] \psi= c.
\]
Let us write this functionality
\[
    \psi \leftarrow \texttt{solveHelmholtz}(a, b, c)
\]
Solving the Laplace equation (or Poisson equation) is a special case of the Helmholtz equation with $a=0$ and $b=\epsilon_0$, i.e.
\[
    \phi \leftarrow \texttt{solveHelmholtz}(0, \epsilon_0, q_i n_i^g - e n_e).
\]
At each RK stage, Gkeyll needs to compute the electrostatic potential $\phi$ from the current distribution functions $f_s$ using the PFLR QNE:
1. To build the right-hand side (RHS), we evaluate the gyrocenter ion density, and electron density as,
\[
    n_i^g = \int dv^3 J f_i,\quad n_e = \int dv^3 J f_e,
\]
respectively. 
2. We compute the modified gyrocenter ion density by solving its Helmholtz equation,
\[
    \tilde n_i^g \leftarrow \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^2,~c=n_i^g\right).
\]
3. We compute the modified potential by solving the PFLR QNE,
\[
    \hat\phi \leftarrow \texttt{solveHelmholtz}\left(a=0,~b=\epsilon_0\rho_{i0}^2,~c=q_i \hat n_i^g - e n_e\right).
\]
4. We obtain the electrostatic potential by evaluating,
\[
   \phi \leftarrow \left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\hat\phi.
\]
5. We compute $\tilde \phi$ from the potential $\phi$ as,
\[
    \tilde \phi = \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^{2},~c=\phi\right).
\]
which enters the Hamiltonian as the FLR corrected potential term, i.e.
\[
    H_s = \frac{1}{2} m_s v_\parallel^2 + \mu B + q_s \tilde \phi.
\]

#### Notes on current implementation (08/06/25)
In the current state of Gkeyll, the field is computed at each RK stage from the densities using the updater defined as ([L247](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L247))
```c
f->deflated_fem_poisson = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
    app->local, f->global_sub_range, f->epsilon, 0, f->info.poisson_bcs, f->info.bias_plane_list, app->use_gpu);
```
or using the `gkyl_fem_poisson_perp_new` function. Using this updater performs step 1 and 3 above but seems to **skip step 2**, assuming $\tilde n_i^g = n_i^g$. This may not be a problem, but it should be added.
At this stage (~3) we have
\[
    \phi = \texttt{solveHelmholtz}(0, \epsilon_0, q_i n_i^g - e n_e),
\]

Next, the current code uses an FLR operator, `flr_op`, defined as ([L439](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L439))
```c
f->flr_op = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
    app->local, app->local, f->flr_rhoSq_sum, f->flr_kSq, flr_bc, NULL, app->use_gpu);
```
to solve a new Helmholtz problem with $a=-1$ ([L423](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L423)) and $b=\sum_s \rho_s^2$ ([L416](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L416)). The `flr_op` updater is used line ([L616](https://github.com/ammarhakim/gkeyll/blob/94664d7f14a68f1f8721c03c34f334f9e10acb79/gyrokinetic/apps/gk_field.c#L616)) solving the equation
\[
    \left(1 - \rho_{i0}^2 \nabla_\perp^2\right) \varphi = \phi,
\]
for $\varphi$. It is unclear to me what $\varphi$ represents.We should instead evaluate
\[
   \phi \leftarrow \frac{\left(1 - \rho_{i0}^2 \nabla^2_\perp\right)}{\rho_{i0}^2}\phi.
\]
to perform step 4 above.

Finally, we should compute $\tilde \phi$ using an updater similar to the one used for $\phi$ but with $a=-1$ and $b=\frac{1}{2}\rho_{i0}^2$, i.e.
```c
    f->flr_op = gkyl_deflated_fem_poisson_new(app->grid, app->basis_on_dev, app->basis,
      app->local, app->local, 1, f->flr_kSq, flr_bc, NULL, app->use_gpu);
```
to solve the equation
\[
    \left(1 - \frac{1}{2}\rho_{i0}^2 \nabla_\perp^2\right) \tilde \phi = \phi,
\]
for $\tilde \phi$. This would perform step 5 above.