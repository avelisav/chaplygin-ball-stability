# Technical plotting notes

This appendix supplements the [research overview and mathematical derivations](README.md). It documents the numerical conventions used in the original Python notebooks, the parameter configurations, and the scope of computational verification.

## 1. Code notation

In the analytical derivation, the inertia tensor is written as $J=\mathrm{diag}(A,B,C)$. In the computational implementation, the symbol C is replaced by G to avoid a conflict with Mathematica's built-in C symbol. The same convention is retained in Python.

| Mathematical notation | Python notation | Meaning |
|---|---|---|
| $A,B,C$ | A, B, G | Principal moments of inertia |
| $g$ | g | Fixed value of the conserved momentum projection |
| $mR^2$ | d | Mass–radius parameter |
| $\lambda$ | l | Parameter of the critical-value curves |
| $n(\lambda),h(\lambda)$ | n, h (and branch-specific arrays) | Squared momentum and energy coordinates |

The code symbol G must not be confused with the conserved quantity $G$ in the analytical derivation.

## 2. Numerical configurations

| Notebook | Inertia tuple (code order) | $mR^2$ | $g$ | Gyrostatic momentum |
|---|---|---|---|---|
| [bd.ipynb](notebooks/python/bd.ipynb) | (3, 6.5, 10) | 2 | 0 | (0.8, 0.7, 0.5) |
| [bdg.ipynb](notebooks/python/bdg.ipynb) | (3, 6.5, 10) | 5 | 0.3 | (0.8, 0.7, 0.5) |
| [bdg1.ipynb](notebooks/python/bdg1.ipynb) | (3, 2, 1) | 1 | 0.3 | (0,0,0); (0,1,0); (0,0,1) |

### Correction to the original captions

In Figures 6.1–6.2 of the [thesis](documents/Thesis.pdf) and slides 18–19 of the [defense presentation](documents/Defense_Slides.pdf), the inertia tuple is printed as (10, 6.5, 3). The intended numerical component order is (3, 6.5, 10). The original documents and figures are retained unchanged.

The ascending numerical order in these two examples differs from the descending inertia convention of the analytical derivation. The interval labels in the original legends retain the analytical notation; their interpretation therefore requires care when associating the plotted branches with the code's inertia components. The comparative examples in Figures 6.3–6.5 use descending order.

## 3. Parameter intervals and admissibility

The regular parametric expressions in Eq. 6.3 of the thesis contain denominators that become singular at $\lambda=0$ and at principal inertia values, except where terms can be removed or exceptional cases treated separately. Parameter intervals were selected to investigate representative branches, compare configurations with reference literature, and obtain readable visualizations. They are illustrative numerical ranges, rather than a systematic continuation algorithm.

For the gyrostat system,

$$
G=(\mathbf M+\mathbf K,\boldsymbol\gamma),\qquad
N=(\mathbf M+\mathbf K,\mathbf M+\mathbf K).
$$

Since $(\boldsymbol\gamma,\boldsymbol\gamma)=1$, the Cauchy–Schwarz inequality implies

$$
n\geq g^2.
$$

Other lower thresholds for energy and momentum coordinates were obtained from the analytical stationary conditions and the branch-specific restrictions discussed in Chapter 6 of the thesis.

## 4. Coordinate clipping

In the original visualization, coordinate-wise clipping was employed to represent the analytically motivated lower bounds. For example, the implementation uses operations of the form:

~~~python
n_values21 = np.maximum(n_values2, n_min21)
h_values21 = np.maximum(h_values2, h_min21)
~~~

This operation replaces values below the specified threshold with the threshold itself. It is not, in general, equivalent to restricting the domain of the parametric expressions. Depending on the branch, it can create horizontal or vertical boundary segments.

A diagnostic execution yielded the following observations:

| Notebook | Observed clipping behavior |
|---|---|
| bd.ipynb | No NumPy maximum clipping |
| bdg.ipynb | For the examined blue branch, 13,004 of 50,000 samples were altered in each coordinate |
| bdg1.ipynb (baseline) | One of 500 samples per coordinate and branch was altered |
| bdg1.ipynb (gyrostat cases) | Multiple sampled coordinates were altered |

The counts are per coordinate and do not establish the number of distinct modified points or visible artifacts. The analytical motivation for the thresholds is established, but exact agreement of every clipped segment with the corresponding analytical critical set has not been independently verified.

For a generalized numerical implementation, branch-specific compatibility masks and analytically determined endpoints could be considered instead of coordinate-wise clipping. Such a revision would require checking each branch separately. The original implementation is preserved as a record of the thesis calculations.

## 5. Computational verification

All five Mathematica notebooks were successfully reevaluated locally in December 2026. A separate fresh-process execution check of the original Python code also completed successfully using a noninteractive Matplotlib backend.

These checks establish execution of the tested files, not a proof of mathematical correctness, exact figure reproduction, or a full analytical classification of the gyrostat model.

The repository therefore preserves the original working notebooks and distinguishes symbolic stability results from numerical visualization and qualitative interpretation. See the [README](README.md) for the main results, figure mapping, references and execution instructions.
