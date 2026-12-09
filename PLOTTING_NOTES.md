# Plotting conventions and verification

## Notation

I use $J=\operatorname{diag}(A,B,C)$ for the principal inertia tensor in my analytical work. In Mathematica I substitute G for C because C is a built-in symbol, and I retain that convention in Python. The conserved momentum projection $G$ is a different quantity, written as g in the plotting code. I use d for $mR^2$ and l for $\lambda$ in the Python functions.

## Numerical examples

| Notebook | Inertia tuple (code order) | $mR^2$ | $g$ | Gyrostatic momentum |
|---|---|---|---|---|
| bd.ipynb | (3, 6.5, 10) | 2 | 0 | (0.8, 0.7, 0.5) |
| bdg.ipynb | (3, 6.5, 10) | 5 | 0.3 | (0.8, 0.7, 0.5) |
| bdg1.ipynb | (3, 2, 1) | 1 | 0.3 | (0,0,0); (0,1,0); (0,0,1) |

The reversed tuple in the original thesis Figures 6.1–6.2 and defense slides 18–19 is a typographical error. I retain the original PDFs as historical records. The ascending code order for these two examples differs from the descending inertia convention in my analytical derivation; the original legend labels and interval ordering should be interpreted with this difference in mind. I selected representative plotting intervals and compared examples with parameter sets from the reference literature.

## Analytical constraints and plotting convention

Let $h,n,g$ denote values of $H,N,G$. For the gyrostat model, $G=(M+K,\gamma)$, $N=(M+K,M+K)$ and $(\gamma,\gamma)=1$. Cauchy–Schwarz gives $n\geq g^2$. My other coordinate thresholds likewise originate from analytically derived restrictions on energy and momentum values.

In the original Python visualization I used coordinate-wise clipping with NumPy maximum to enforce lower plotting thresholds. This replaces coordinates below a threshold rather than excluding the corresponding parameter samples. Consequently it is not generally equivalent to a branch-specific admissibility mask and may introduce boundary segments. The exact correspondence of every clipped segment with the analytical bifurcation set remains to be verified.

## Computational checks

I reevaluated all five Mathematica notebooks successfully in December 2026. A separate fresh-process execution check of the Python code also completed successfully. A diagnostic of the clipping operation found that it modifies sampled coordinates in bdg.ipynb and bdg1.ipynb; these counts do not establish the number of visible artifacts. I preserve the original calculations and figures as records of my thesis work. For a future generalized solver, I would examine branch-specific masks, singular parameter values and analytical endpoints.

See [the research article](PROJECT_PAGE.md) and Chapter 6 of my thesis for the analytical context.
