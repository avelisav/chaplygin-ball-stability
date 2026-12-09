# Study of the Stability of Chaplygin’s Ball with and without a Gyrostat on a Plane with an Arbitrary Friction Law

**Anastasiia Vasileva**  
BSc Physics · Constructor University, School of Science · May 2025  
Supervisor: Ivan Ovsyannikov · Second reader: Peter Schupp

**Academic recognition:** 2025 Dean’s Prize — Outstanding Bachelor’s Thesis.

[Full thesis (PDF)](documents/Thesis.pdf) · [Defense presentation (PDF)](documents/Defense_Slides.pdf) · [Technical plotting notes](PLOTTING_NOTES.md)

## Contents

- [Research overview](#research-overview)
- [Physical and mathematical model](#physical-and-mathematical-model)
- [Stationary motions](#stationary-motions)
- [Stability analysis](#stability-analysis)
- [Gyrostat extension](#gyrostat-extension)
- [Bifurcation analysis](#bifurcation-analysis)
- [Computational methodology](#computational-methodology)
- [Research materials and reproducibility](#research-materials-and-reproducibility)
- [Scope and future research](#scope-and-future-research)
- [Research context and references](#research-context-and-references)
- [Supervisor feedback](#supervisor-feedback)

## Research overview

The dynamics of nonholonomic mechanical systems are governed by restrictions on admissible velocities rather than purely geometrical constraints on position. Chaplygin’s ball provides a classical example: a dynamically asymmetric rigid sphere whose geometric centre coincides with its centre of mass, but whose principal moments of inertia are distinct.

In this work, we investigate the stationary motions of the ball on a rough horizontal plane under a general dissipative friction law. The model is subsequently extended by introducing a gyrostat, represented by a constant internal angular momentum in body coordinates. The objective is to examine how frictional dissipation and gyrostatic momentum influence the structure of stationary motions and their stability.

The investigation combines analytical mechanics, constrained energy–Lyapunov analysis, symbolic computation in Wolfram Mathematica, and parametric visualization in Python.

### Main results

- Stationary conditions were derived from the constrained energy functional, and the corresponding motions were examined for three relative orientations of the contact-point angular momentum and the plane normal.
- The second variation of the augmented functional was evaluated on the admissible perturbation space. For the non-gyrostat system, the stability criterion associated with rotation about the maximal-inertia axis was recovered under the assumptions of the dissipative model.
- The equations and invariants were extended to incorporate constant gyrostatic momentum.
- Energy–momentum bifurcation diagrams were constructed for the general gyrostat model and for selected principal-axis configurations.
- Changes in the critical branches were interpreted qualitatively in relation to possible bifurcations and stabilization mechanisms. A complete analytical classification of the gyrostat critical solutions was beyond the scope of the thesis.

## Physical and mathematical model

We consider a ball of mass $m$, radius $R$, and inertia tensor

$$
J=\mathrm{diag}(A,B,C),\qquad A>B>C,
$$

where the descending order is the convention adopted in the analytical derivation. The contact is idealized as a single point; additional torques due to a finite contact patch are neglected. Slipping is permitted away from stationary rolling motions.

### Notation

| Symbol | Definition |
|---|---|
| $m,R$ | Mass and radius |
| $J$ | Inertia tensor in body coordinates |
| $A,B,C$ | Principal moments of inertia |
| $\mathbf v$ | Centre-of-mass velocity |
| $\boldsymbol\omega$ | Angular velocity |
| $\boldsymbol\gamma$ | Unit upward normal in body coordinates |
| $\mathbf u$ | Slip velocity at the contact point |
| $\mathbf F$ | Friction force |
| $\mathbf M$ | Angular momentum about the contact point |
| $\mathbf K$ | Constant body-frame gyrostatic momentum |
| $H$ | Mechanical energy of the ball |
| $G$ | Conserved projection of the contact-point momentum (including the gyrostat when present) |
| $N$ | Squared norm of the contact-point momentum (including the gyrostat when present) |
| $h,n,g$ | Values of $H,N,G$ used in the bifurcation diagrams |
| $\lambda_1,\lambda_2,\lambda_3$ | Lagrange multipliers |
| $\lambda$ | Parameter used to describe the gyrostat critical curves |

### Friction law and equations of motion

The slip velocity is defined by

$$
\mathbf u=\mathbf v-R(\boldsymbol\omega\times\boldsymbol\gamma).
$$

The friction law is assumed to satisfy

$$
(\mathbf F,\mathbf u)<0\quad\text{if }\mathbf u\ne0,\qquad
\mathbf F=0\quad\text{if }\mathbf u=0.
$$

In the body-fixed reference frame, the equations of motion take the form

$$
\begin{aligned}
m\dot{\mathbf v}+\boldsymbol\omega\times(m\mathbf v)&=\mathbf F,\\
J\dot{\boldsymbol\omega}+\boldsymbol\omega\times(J\boldsymbol\omega)&=-R(\boldsymbol\gamma\times\mathbf F),\\
\dot{\boldsymbol\gamma}+\boldsymbol\omega\times\boldsymbol\gamma&=0.
\end{aligned}
$$

The angular momentum about the contact point is

$$
\mathbf M=J\boldsymbol\omega+mR(\boldsymbol\gamma\times\mathbf v),
$$

and satisfies $\dot{\mathbf M}+\boldsymbol\omega\times\mathbf M=0$.

### First integrals and energy dissipation

Three invariants are retained in the presence of slipping:

$$
(\boldsymbol\gamma,\boldsymbol\gamma)=1,\qquad
(J\boldsymbol\omega,\boldsymbol\gamma)=G,\qquad
(\mathbf M,\mathbf M)=N.
$$

Since $(\mathbf M,\boldsymbol\gamma)=G$, the Cauchy–Schwarz inequality gives $N\geq G^2$.

The mechanical energy is

$$
H=\frac12m(\mathbf v,\mathbf v)+\frac12(J\boldsymbol\omega,\boldsymbol\omega),
\qquad
\dot H=(\mathbf F,\mathbf u)\leq0.
$$

Consequently, energy decreases during slipping and remains constant during pure rolling. This dissipation property provides the basis for the energy–Lyapunov analysis developed in Chapters 2–4 of the thesis.

## Stationary motions

To identify stationary motions, we consider the critical points of the energy at fixed values of the three invariants. The constraints are incorporated through the augmented functional

$$
\begin{aligned}
\mathcal L={}&H-\lambda_1[(\boldsymbol\gamma,\boldsymbol\gamma)-1]\\
&-\lambda_2[(J\boldsymbol\omega,\boldsymbol\gamma)-G]\\
&-\lambda_3[(\mathbf M,\mathbf M)-N].
\end{aligned}
$$

Variation with respect to the dynamical variables yields the stationary conditions. Three configurations are distinguished.

| Vertical rotation | Horizontal rolling | General stationary motion |
|---|---|---|
| ![Vertical rotation](figures/vertical_rotation.webp) | ![Horizontal rolling](figures/horizontal_rolling.webp) | ![General stationary motion](figures/general_motion.webp) |
| $\mathbf M\parallel\boldsymbol\gamma$ | $\mathbf M\perp\boldsymbol\gamma$ | Neither parallel nor perpendicular |
| Pure rotation about the vertical axis; centre of mass at rest. | Pure rolling with a horizontal rotation axis. | Rotation about a principal inertia axis with rolling without slipping. |

*Figures 3.1–3.3 of the thesis; defense slides 7, 8 and 11.*

For a stationary rotation about the principal axis associated with $A$, the energy is expressed in terms of the first integrals as (Eq. 3.15)

$$
H=\frac{N+mR^2G^2/A}{2(A+mR^2)}.
$$

Analogous expressions are obtained for the other principal axes.

## Stability analysis

The energy–Lyapunov method is applied to investigate the stability of the stationary motions of the non-gyrostat system. Small perturbations are introduced around a stationary solution. In the regular general case, eight perturbation variables are reduced to five independent coordinates by solving the three linearized constraints.

The second variation of the augmented functional is then represented as a quadratic form on the admissible perturbation space. Its definiteness is examined using the leading principal minors of the corresponding matrix (Sylvester’s criterion).

The symbolic calculations yield

$$
\Delta_1>0,\quad\Delta_2>0,\quad\Delta_3=m^3>0,
$$

$$
\Delta_4=\frac{(A-B)Bm^3}{A},\qquad
\Delta_5=\frac{(A-B)(A-C)BCm^3}{A^2}.
$$

For positive mass and principal inertias, with $A$ denoting the axis under investigation, the quadratic form is positive definite when $A>\max(B,C)$. For the intermediate and minimal axes, it is not positive definite.

Under the assumptions and stability argument of the dissipative model, the maximal-inertia-axis rotation corresponds to the energy-minimizing stable motion. This result is developed in Chapter 4 and Appendix A, building on the earlier analysis by Ovsyannikov (2012). The sign test alone is not a general proof of asymptotic stability for arbitrary dynamical systems.

## Gyrostat extension

We now introduce an internal rotor whose gyrostatic momentum $\mathbf K$ remains constant in the body-fixed frame. The momentum equation becomes

$$
\dot{\mathbf M}+\boldsymbol\omega\times(\mathbf M+\mathbf K)=0.
$$

The momentum-related invariants generalize to

$$
G=(\mathbf M+\mathbf K,\boldsymbol\gamma),\qquad
N=(\mathbf M+\mathbf K,\mathbf M+\mathbf K).
$$

The constraint $N\geq G^2$ is preserved. The corresponding augmented functional is

$$
\begin{aligned}
\mathcal L_{\mathrm{gyr}}={}&H-\lambda_1[(\boldsymbol\gamma,\boldsymbol\gamma)-1]\\
&-\lambda_2[(J\boldsymbol\omega+\mathbf K,\boldsymbol\gamma)-G]\\
&-\lambda_3[(\mathbf M+\mathbf K,\mathbf M+\mathbf K)-N].
\end{aligned}
$$

For the regular general case, the stationary relation can be written as

$$
J\boldsymbol\omega+\mathbf K=\lambda\boldsymbol\omega,\qquad
\lambda=\frac{1-2\lambda_3mR^2}{2\lambda_3}.
$$

Away from singular values of $\lambda$, this yields

$$
\boldsymbol\omega=(\lambda I-J)^{-1}\mathbf K,
$$

where $I$ is the identity matrix. This representation forms the basis of the parametric bifurcation analysis.

## Bifurcation analysis

Let $h,n,g$ denote the values of $H,N,G$. For a fixed $g$, the critical-value curves are investigated in the $(n,h)$ plane. In particular, the physical admissibility condition is $n\geq g^2$.

### Reference system without a gyrostat

For $\mathbf K=0$, the bifurcation complex comprises three principal-axis rays,

$$
\sigma_i:\quad h_i(n)=\frac{n+mR^2g^2/J_i}{2(J_i+mR^2)},
\qquad n\geq g^2,\quad i=1,2,3,
$$

together with the segment $\tau$ on the constraint line $n=g^2$ (Eq. 6.6).

![Bifurcation diagram without gyrostat](figures/baseline.webp)

*Figure 6.3. Reference configuration:* $J=\mathrm{diag}(3,2,1)$, $mR^2=1$, $g=0.3$. *The lowest principal-axis ray corresponds to the maximal-inertia rotation.*

### General gyrostat model

Writing $\mathbf K=(k_1,k_2,k_3)$ and $J_1=A,\ J_2=B,\ J_3=C$, the regular critical curves are expressed parametrically (Eq. 6.3):

$$
n(\lambda)=(\lambda+mR^2)^2
\left[\sum_{i=1}^{3}\frac{k_i^2}{(J_i-\lambda)^2}
-\frac{g^2}{\lambda^2}\right]+g^2,
$$

$$
h(\lambda)=\frac12\left[
\sum_{i=1}^{3}\frac{k_i^2(J_i+mR^2)}{(J_i-\lambda)^2}
-\frac{mR^2g^2}{\lambda^2}\right].
$$

These expressions describe the regular branches away from singular denominators, subject to the compatibility conditions of the stationary equations. The bifurcation complex also includes the cut $\sigma_0$ when $g=0$, the boundary segment $\tau$ at $n=g^2$, and the point $T_0$ at $h=0,\ n=(\mathbf K,\mathbf K)$ when admissible. Additional rays arise when components of the gyrostatic momentum vanish. Their derivations are given in Sections 6.2–6.4 of the thesis.

![General gyrostat at g=0](figures/gyrostat_g0.webp)

*Figure 6.1. General gyrostat:* $J=\mathrm{diag}(3,6.5,10)$, $\mathbf K=(0.8,0.7,0.5)$, $mR^2=2$, $g=0$.

![General gyrostat at g=0.3](figures/gyrostat_g03.webp)

*Figure 6.2. General gyrostat: same numerical inertia tuple and gyrostatic momentum,* $mR^2=5$, $g=0.3$.

Both $g$ and $mR^2$ differ between these examples; they are not an isolated single-parameter comparison. The inertia tuple printed in the original thesis captions and defense slides is reversed relative to the code; see the [technical notes](PLOTTING_NOTES.md) for the correction and original legend convention.

### Gyrostatic momentum along the intermediate inertia axis

![Intermediate-axis gyrostat](figures/intermediate_axis.webp)

*Figure 6.4.* $J=\mathrm{diag}(3,2,1)$, $mR^2=1$, $g=0.3$, $\mathbf K=(0,1,0)$.

### Gyrostatic momentum along the minimum inertia axis

![Minimum-axis gyrostat](figures/minimum_axis.webp)

*Figure 6.5.* $J=\mathrm{diag}(3,2,1)$, $mR^2=1$, $g=0.3$, $\mathbf K=(0,0,1)$.

By comparing Figures 6.3–6.5, we examine how the critical-curve structure changes when gyrostatic momentum is aligned with the intermediate or minimal inertia axis. The branch intersections and splitting motivate a qualitative interpretation in terms of possible pitchfork and other bifurcations. These diagrams do not by themselves establish the stability of all gyrostat critical trajectories. The original plots use different axis ranges, which should be taken into account in visual comparisons.

## Computational methodology

The analytical derivations were supported by symbolic computation and scientific visualization. Mathematica 14.2 was used to define the constrained functional, calculate derivatives, eliminate dependent perturbations, construct quadratic-form matrices and evaluate principal minors. Exploratory bifurcation calculations were also performed in Mathematica; the final diagrams were generated using Python, NumPy and Matplotlib.

The workflow can be summarized as follows:

1. Formulation of the physical model and invariants.
2. Construction of the augmented energy functional.
3. Symbolic differentiation and second-order perturbation analysis.
4. Elimination of dependent variables using the linearized constraints.
5. Evaluation of the quadratic form and principal minors.
6. Parametric evaluation and visualization of the bifurcation curves.

### Mathematica notebooks

| Notebook | Purpose |
|---|---|
| [nogyrostat.nb](notebooks/mathematica/nogyrostat.nb) | Symbolic model and perturbation calculations without a gyrostat |
| [nogyrostat_coeff.nb](notebooks/mathematica/nogyrostat_coeff.nb) | Quadratic-form coefficients and principal minors |
| [gyrostat.nb](notebooks/mathematica/gyrostat.nb) | Symbolic investigations of the gyrostat extension |
| [gyrostat_coeff.nb](notebooks/mathematica/gyrostat_coeff.nb) | Working coefficient worksheet associated with the gyrostat extension |
| [gyr2.nb](notebooks/mathematica/gyr2.nb) | Exploratory bifurcation calculations and plotting |

### Python notebooks

| Notebook | Purpose |
|---|---|
| [bd.ipynb](notebooks/python/bd.ipynb) | General gyrostat, $g=0$ |
| [bdg.ipynb](notebooks/python/bdg.ipynb) | General gyrostat, $g=0.3$ |
| [bdg1.ipynb](notebooks/python/bdg1.ipynb) | Non-gyrostat reference and two axis-aligned gyrostat cases |

## Research materials and reproducibility

- [Bachelor’s thesis](documents/Thesis.pdf)
- [Defense slides](documents/Defense_Slides.pdf)
- [Original figures](figures/)
- [Symbolic notebooks](notebooks/mathematica/)
- [Python notebooks](notebooks/python/)
- [Plotting conventions and technical verification](PLOTTING_NOTES.md)

### Figure mapping

| File | Thesis figure | Defense slide | Source |
|---|---|---|---|
| [vertical_rotation.webp](figures/vertical_rotation.webp) | 3.1 | 7 | Physical illustration |
| [horizontal_rolling.webp](figures/horizontal_rolling.webp) | 3.2 | 8 | Physical illustration |
| [general_motion.webp](figures/general_motion.webp) | 3.3 | 11 | Physical illustration |
| [gyrostat_g0.webp](figures/gyrostat_g0.webp) | 6.1 | 18 | bd.ipynb |
| [gyrostat_g03.webp](figures/gyrostat_g03.webp) | 6.2 | 19 | bdg.ipynb |
| [baseline.webp](figures/baseline.webp) | 6.3 | 21 | bdg1.ipynb |
| [intermediate_axis.webp](figures/intermediate_axis.webp) | 6.4 | 22 | bdg1.ipynb |
| [minimum_axis.webp](figures/minimum_axis.webp) | 6.5 | 23 | bdg1.ipynb |

### Execution

For Python, create a virtual environment and install the dependencies:

~~~bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
~~~

Open the notebooks in the Python folder, restart the kernel and run all cells. Figures are saved in the notebook's working directory by the original code.

For Mathematica, open the individual .nb files in Wolfram Mathematica, restart the local kernel and evaluate the notebook. All five Mathematica notebooks were successfully reevaluated in December 2026 by the researcher. The original Python code also passed a fresh-process execution check. Successful execution does not constitute independent mathematical validation.

### Notation in the code

The code symbol G represents the third principal inertia $C$, since C is a built-in Mathematica symbol. It must not be confused with the conserved projection $G$, represented by g in the Python plotting code. Further numerical conventions, parameter sets, plotting restrictions and verification details are provided in [PLOTTING_NOTES.md](PLOTTING_NOTES.md).

## Scope and future research

This investigation was conducted under the idealized assumption of point contact with dissipative friction during slipping. Finite contact patches and rolling-resistance torques are not included. The non-gyrostat stability derivation and the qualitative interpretation of gyrostat bifurcations should therefore be distinguished, and a complete topological or differential-geometric classification of gyrostat critical solutions remains outside the scope of the thesis.

The original notebooks and figures are retained as research working materials rather than a general-purpose bifurcation solver. Coordinate thresholds were motivated by analytically derived admissibility conditions; the exact correspondence of every clipped segment with the analytical bifurcation set has not been independently established.

Potential extensions include more realistic friction models, adjustable gyrostatic momentum and further analytical classification of critical trajectories. The mathematical and computational foundations developed here also motivate subsequent research in computational physics, inverse problems and physics-informed scientific machine learning. Machine learning was not employed in this thesis.

## Research context and references

The thesis was completed under the supervision of Ivan Ovsyannikov and continues his earlier research on dissipative Chaplygin-ball dynamics. The analytical and computational work presented here builds on established results in nonholonomic mechanics, stability theory and bifurcation analysis.

Selected references:

- S. A. Chaplygin, *On the rolling of a ball on a horizontal plane*, Mathematical Collection, vol. 24, pp. 76–101, 1903.
- I. I. Ovsyannikov, *On the stability of the Chaplygin ball motion on a plane with an arbitrary friction law*, Mekhanika, no. 4, pp. 140–145, 2012.
- A. Y. Moskvin, *Chaplygin’s ball with a gyrostat: special solutions*, Nonlinear Dynamics, vol. 5, no. 3, pp. 345–356, 2009.
- A. A. Kilin, *The dynamics of Chaplygin ball: The qualitative and computer analysis*, Regular and Chaotic Dynamics, vol. 6, no. 3, pp. 291–306, 2001.
- Y. A. Kuznetsov, *Elements of Applied Bifurcation Theory*, Springer, 2004.

The full bibliography is provided in the [thesis](documents/Thesis.pdf).

## Supervisor feedback

> Anastasiia’s thesis addressed a challenging topic, especially for an undergraduate student, and was in fact a continuation of my own research. The project required careful formulation of a complex mechanical problem, rigorous mathematical reasoning, and the ability to connect formal results with their physical meaning. What impressed me most was that Anastasiia never approached the thesis as a purely technical or formal exercise. She was motivated not only to derive stability conditions, but also to understand and interpret them. She clearly grasped that a critical parameter value is not merely an algebraic result, but a point at which the qualitative behavior of the mechanical system changes. Her work demonstrated a strong ability to move confidently between mathematical analysis, geometrical insight, and physical intuition.
> 
> Throughout the thesis process, Anastasiia distinguished herself by her independence, persistence, and seriousness of purpose. She was required to go well beyond the boundaries of standard coursework, and she met this challenge with patience and discipline. In our discussions, she consistently identified the aspects of the problem that required deeper investigation and approached them thoughtfully and carefully. She showed both close attention to detail and a broader understanding of the structure of mechanical systems.
> 
> I was also particularly impressed by Anastasiia’s appreciation of the role of computation in mechanics. She understood that computational methods are not merely tools for obtaining numerical results, but are equally important for testing, visualizing, and interpreting analytical models. This perspective, in my view, is especially valuable for advanced study in computational mechanics and suggests that she is well prepared to grow in this field.
> 
> Her work was recognized with the Dean’s Prize Award, an honor that was fully deserved. Anastasiia chose a difficult topic, pursued it with determination, and demonstrated a level of engagement and intellectual commitment well beyond what is normally expected at the Bachelor level.

— Ivan Ovsyannikov, thesis supervisor, academic recommendation dated 29 May 2026.
