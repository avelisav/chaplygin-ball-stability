# Stability of Chaplygin’s Ball with and without a Gyrostat

**Anastasiia Vasileva** · BSc Physics, Constructor University · 2025  
Supervisor: Ivan Ovsyannikov · Second reader: Peter Schupp

Recognized with the 2025 Dean’s Prize for Outstanding Bachelor’s Thesis.

## Overview

This research studies stationary motions and their stability for a dynamically asymmetric spherical rigid body on a horizontal plane subject to a general dissipative friction law. It combines constrained energy analysis, symbolic computation and parametric bifurcation visualization to investigate how internal gyrostatic momentum modifies the critical-motion structure.

See [the portfolio article](PROJECT_PAGE.md) for the scientific narrative and original figures.

## Computational material

| File | Purpose | Status |
|---|---|---|
| `notebooks/mathematica/nogyrostat.nb` | Symbolic model and perturbation calculations | Original working notebook; author reports successful evaluation |
| `notebooks/mathematica/nogyrostat_coeff.nb` | Quadratic-form coefficients and principal minors | Original working notebook; author reports successful evaluation |
| `notebooks/mathematica/gyrostat.nb` | Gyrostat extension | Original working notebook; author reports successful evaluation |
| `notebooks/mathematica/gyrostat_coeff.nb` | Gyrostat coefficient worksheet | Author reports successful evaluation; scope not independently audited |
| `notebooks/mathematica/gyr2.nb` | Exploratory bifurcation work | Original working notebook; author reports successful evaluation |
| `notebooks/python/bd.ipynb` | General gyrostat, g=0 | Code cells executed successfully |
| `notebooks/python/bdg.ipynb` | General gyrostat, g=0.3 | Code cells executed successfully |
| `notebooks/python/bdg1.ipynb` | Baseline and two axis-aligned gyrostat cases | Code cells executed successfully |

The Python notebooks are the final plotting workflow; Mathematica was used for symbolic calculations and exploratory plotting. Original notebooks are preserved unchanged. The Python cells were executed sequentially in separate fresh Python processes with a noninteractive Matplotlib backend; all returned successfully. This is a smoke test, not a mathematical validation or a pixel-by-pixel comparison with the original figures.

## Running the Python notebooks

```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open each notebook under `notebooks/python/` and use Restart Kernel and Run All. The original code saves figures in its working directory. Mathematica 14.2 was used for the symbolic research; open the `.nb` files locally and evaluate after restarting the kernel. The author reports successful evaluation of all five Mathematica notebooks in December 2026. Independent Mathematica execution and mathematical verification have not been performed.

## Figure mapping

| Figure file | Thesis figure | Defense slide | Source notebook |
|---|---|---|---|
| `gyrostat_g0.webp` | 6.1 | 18 | bd.ipynb |
| `gyrostat_g03.webp` | 6.2 | 19 | bdg.ipynb |
| `baseline.webp` | 6.3 | 21 | bdg1.ipynb |
| `intermediate_axis.webp` | 6.4 | 22 | bdg1.ipynb |
| `minimum_axis.webp` | 6.5 | 23 | bdg1.ipynb |

## Scope and limitations

The non-gyrostat stability analysis and the qualitative interpretation of gyrostat bifurcations are distinct contributions. A complete analytical classification of the gyrostat critical solutions was outside the thesis scope. The plots contain manually selected parameter ranges, branch clipping and hard-coded points; these should be audited before describing the plotting workflow as a general-purpose solver. In the code, `G` denotes the inertia written as $C$ in the mathematical notation, to avoid Mathematica’s built-in `C` symbol. The integral of motion $G$ is a separate quantity (represented by `g` in the plotting code). In `bd.ipynb` and `bdg.ipynb`, the actual inertia tuple is (3, 6.5, 10), in code component order; the reversed tuple in the defense slides is an author-confirmed typo. Plotting intervals were selected for representative visualizations, and the author reports using literature parameter sets for comparison. These examples are not a general-purpose solver. Coordinate-wise clipping with `np.maximum` modifies sampled coordinates in `bdg.ipynb` and `bdg1.ipynb`; see [plotting notes](PLOTTING_NOTES.md).

## Research attribution

The thesis continues earlier research by Ivan Ovsyannikov. Relevant foundational references include S. A. Chaplygin (1903), I. I. Ovsyannikov (2012), and A. Y. Moskvin (2009), as cited in the thesis. This repository documents undergraduate research, not a claim of independent discovery of all underlying results.

**Private working draft:** confirm permission for public distribution of the notebooks and figures before publishing. No public license has been assigned. The recommendation letter and personal documents are intentionally excluded.


The author confirms that the coordinate thresholds originate from analytically derived restrictions on the admissible energy–momentum values, including $n\geq g^2$, rather than purely aesthetic choices. Coordinate-wise clipping is the original visualization convention used to represent those bounds; it is not generally equivalent to a branch-specific domain mask. Exact agreement of clipped segments with the analytical bifurcation set has not been independently verified.
