# Nonlinear Stability and Bifurcations of Chaplygin’s Ball

*Bachelor’s thesis · Constructor University · 2025*  
**Dean’s Prize — Outstanding Bachelor’s Thesis**

Supervisor: Ivan Ovsyannikov · Second reader: Peter Schupp

## Research overview

How does dissipative friction influence the stable motions of a dynamically asymmetric rolling sphere, and how does an internal rotor change its critical-motion structure? My bachelor’s research addressed this question using analytical mechanics, constrained Lyapunov stability analysis, symbolic computation and bifurcation diagrams.

![General stationary motion](figures/general_motion.webp)

The work builds on earlier research by my supervisor and investigates both the non-gyrostat system and its gyrostat extension.

## Physical model

The ball has a diagonal inertia tensor $J=\mathrm{diag}(A,B,C)$, with $A>B>C$. In the frictional model, slipping is allowed away from stationary rolling motions. The slip velocity is $u=v-R(\omega\times\gamma)$ and the friction force satisfies $(F,u)<0$ for nonzero slip, with $F=0$ at zero slip.

The contact-point angular momentum is $M=J\omega+mR(\gamma\times v)$. The analysis uses the three invariants

$$ (\gamma,\gamma)=1,\qquad (J\omega,\gamma)=G,\qquad (M,M)=N. $$

The mechanical energy is nonincreasing: $\dot H=(F,u)\leq 0$.

## Stationary motions

| Vertical rotation | Horizontal rolling | General stationary motion |
|---|---|---|
| ![Vertical rotation](figures/vertical_rotation.webp) | ![Horizontal rolling](figures/horizontal_rolling.webp) | ![General motion](figures/general_motion.webp) |
| $M\parallel\gamma$ | $M\perp\gamma$ | General oblique configuration |

## Mathematical stability analysis

I used the constrained energy functional

$$\mathcal L=H-\lambda_1[(\gamma,\gamma)-1]-\lambda_2[(J\omega,\gamma)-G]-\lambda_3[(M,M)-N].$$

Stationary conditions follow from variation with respect to the dynamical variables. I introduced eight perturbation variables, eliminated three using the linearized constraints in the regular general case, and evaluated the resulting quadratic form through its principal minors. Mathematica supported the symbolic differentiation, coefficient extraction and determinant calculations.

For the non-gyrostat case, the derived minors satisfy

$$\Delta_1,\Delta_2,\Delta_3>0,\qquad \Delta_4\propto A-B,\qquad \Delta_5\propto(A-B)(A-C).$$

Under the conditions of the constrained analysis, the maximal-inertia-axis solution corresponds to a positive-definite quadratic form and the energy-minimizing stable rotation. The detailed argument and special cases are developed in the thesis.

## Gyrostat extension and computational visualization

An internal rotor introduces a constant body-frame gyrostatic momentum $K$. The momentum-related invariants become $(M+K,\gamma)=G$ and $(M+K,M+K)=N$. I investigated the critical-value curves of the energy-momentum representation and used Python (NumPy and Matplotlib) to visualize the analytical expressions over different parameter intervals.

### Reference case: no gyrostat

![Baseline](figures/baseline.webp)

### Gyrostat aligned with the intermediate inertia axis

![Intermediate-axis gyrostat](figures/intermediate_axis.webp)

### Gyrostat aligned with the minimum inertia axis

![Minimum-axis gyrostat](figures/minimum_axis.webp)

All three cases use $J=\mathrm{diag}(3,2,1)$, $mR^2=1$ and $g=0.3$. The gyrostatic momentum is respectively $(0,0,0)$, $(0,1,0)$ and $(0,0,1)$. The original plots use different axis ranges. The critical branches change with gyrostat orientation; the thesis provides a qualitative interpretation in terms of possible bifurcations and stabilization, rather than a complete analytical stability classification of the gyrostat system.

### Additional parameter configurations

![General gyrostat, g=0](figures/gyrostat_g0.webp)

![General gyrostat, g=0.3](figures/gyrostat_g03.webp)

These illustrate the general gyrostat case for different parameter sets, not an isolated single-parameter comparison. The plotting notebooks use $J=\mathrm{diag}(3,6.5,10)$ in code component order, $K=(0.8,0.7,0.5)$ and $mR^2=2$ or $5$, respectively. The reversed inertia tuple in my original thesis captions (Figures 6.1–6.2) and defense slides (18–19) is a typographical error. The ordering in these examples differs from the descending inertia convention used in the analytical derivation. The original figures use selected plotting intervals and coordinate clipping; see [plotting notes](PLOTTING_NOTES.md).

## Personal contribution and research relevance

My work combined analytical derivations, constrained perturbation analysis, symbolic calculations and Python-based visualization, under the supervision of Ivan Ovsyannikov. It developed my interest in the mathematical structure of physical systems, stability and computational methods. These foundations motivate my current interest in physics-informed scientific machine learning and inverse problems; the thesis itself did not employ machine learning.

## Notation and selected analytical results

Here $\omega$ denotes the angular velocity, $\gamma$ the unit upward normal in body coordinates, $v$ the centre-of-mass velocity, $m$ the mass and $R$ the radius. The values of the energy $H$, squared contact-point momentum $N$ and momentum projection $G$ are denoted by $h,n,g$, respectively. The third principal inertia $C$ appears as the code symbol G, distinct from the conserved projection.

For the non-gyrostat reference system, I obtained the following energy branches (thesis Eq. 6.6):

$h_i(n)=\frac{n+mR^2g^2/J_i}{2(J_i+mR^2)},\qquad n\geq g^2.$

For the gyrostat extension, I used the stationary relation $J\omega+K=\lambda\omega$ to express the regular critical branches parametrically, excluding singular denominators and treating exceptional cases separately. These expressions and their derivations are given in Chapters 5–6 of my thesis.

## Supporting materials

- [Computational repository documentation](README.md)
- [Symbolic notebooks](notebooks/mathematica/)
- [Python visualization notebooks](notebooks/python/)
- [Thesis PDF and defense slides (Google Drive)](https://drive.google.com/drive/folders/1us99HxnsIO1YNmA9EvneG2-BPNt3TWuD?usp=sharing).


I chose coordinate thresholds from analytically derived restrictions on the admissible energy–momentum values, including $n\geq g^2$, rather than purely aesthetic considerations. Coordinate-wise clipping is the original visualization convention used to represent those bounds; it is not generally equivalent to a branch-specific domain mask. I have not established exact agreement of every clipped segment with the analytical bifurcation set.


## Supervisor feedback

> Her work demonstrated a strong ability to move confidently between mathematical analysis, geometrical insight, and physical intuition.

— Ivan Ovsyannikov, my thesis supervisor, recommendation dated 29 May 2026.

*I will obtain permission to publish this excerpt from my private academic recommendation before making the repository public.*
