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
The two Padé approximants considered here are:
\[
    \Gamma_0 = \frac{1}{1 - \nabla \rho_i^2 \nabla_\perp}, \quad \Gamma_1 = \frac{1}{1 - \frac{1}{2}\nabla \rho_i^2 \nabla_\perp},
\]
note that for $k_\perp \rho_i\ll 1$, these operators are reduced to the identity operator, $\Gamma_0 = \Gamma_1 = 1$. We write the Padé finite Larmor radius (PFLR) QNE as,
\[
   \epsilon_0 (1-\Gamma_0) \phi = q_i \Gamma_1n_i^g  - e n_e,
\]
where the potential is now modified by the operator $\Gamma_0$ and the gyrocenter ion density is modified by the operator $\Gamma_1$.  Assuming a constant Larmor radius, $\rho_i=\rho_{i0}$, and noting that
\[
    1-\Gamma_0 = -\frac{\rho_{i0}^2 \nabla^2_\perp}{1 - \rho_{i0}^2 \nabla^2_\perp},
\]
we can rewrite the PFLR QNE as,
\[
   -\epsilon_0 \nabla^2_\perp\left[\frac{\rho_{i0}^2}{1 - \rho_{i0}^2 \nabla^2_\perp}\phi\right] = q_i \left[\frac{1}{1 - \frac{1}{2}\nabla \rho_i^2 \nabla_\perp} n_i^g\right]  - e n_e,
\]
or more compactly,
\[
   -\epsilon_0 \nabla^2_\perp\hat\phi = q_i \tilde n_i^g  - e n_e,
\]
which is of the same form as the original QNE, but with a modified potential, $\hat\phi$, and gyrocenter ion density, $\tilde n_i^g$. [In the following we note $\hat g = \Gamma_0 g$ and $\tilde g = \Gamma_1 g$.]
The modified potential is linked the original one through the Helmholtz equation,
\[
   \left(1 - \rho_{i0}^2 \nabla^2_\perp\right)\hat\phi = \rho_{i0}^2\phi.
\]
Similarly, the modified gyrocenter ion density is given by the solution of the equation,
\[
    \left(1 - \frac{1}{2}\rho_{i0}^2 \nabla_\perp^2\right)\tilde n_i^g = n_i^g.
\]

#### FLR QNE in Gkeyll

Gkeyll has the infrastructure to solve the inhomogeneous Helmholtz equation,
\[
     [- a - b \nabla_\perp^2 ] \psi= c.
\]
Let us write this functionality
\[
    \psi = \texttt{solveHelmholtz}(a, b, c)
\]
At each RK stage, Gkeyll needs to compute the electrostatic potential $\phi$ from the current distribution functions $f_s$ using the PFLR QNE:
1. To build the right-hand side (RHS), we evaluate the gyrocenter ion density, and electron density as,
\[
    n_i^g = \int dv^3 J f_i,\quad n_e = \int dv^3 J f_e,
\]
respectively. 
2. We compute the modified gyrocenter ion density by solving its Helmholtz equation,
\[
    \tilde n_i^g = \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^2,~c=n_i^g\right).
\]
3. We compute the modified potential by solving the PFLR QNE,
\[
    \hat\phi = \texttt{solveHelmholtz}\left(a=0,~b=\epsilon_0,~c=q_i \hat n_i^g - e n_e\right).
\]
4. We obtain the electrostatic potential by evaluating,
\[
   \phi = \frac{\left(1 - \rho_{i0}^2 \nabla^2_\perp\right)}{\rho_{i0}^2}\hat\phi.
\]
5. We compute $\tilde \phi$ from the potential $\phi$ as,
\[
    \tilde \phi = \texttt{solveHelmholtz}\left(a=-1,~b=\frac{1}{2}\rho_{i0}^2,~c=\phi\right).
\]
which enters the Hamiltonian as the FLR corrected potential term, i.e.
\[
    H_s = \frac{1}{2} m_s v_\parallel^2 + \mu B + q_s \tilde \phi.
\]