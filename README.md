# Stability of Chaplygin’s Ball with and without a Gyrostat

**Anastasiia Vasileva** · BSc Physics, Constructor University · 2025  
Supervisor: Ivan Ovsyannikov · Second reader: Peter Schupp  
**2025 Dean’s Prize — Outstanding Bachelor’s Thesis**

## Research overview

In my bachelor’s thesis, I investigated stationary motions of a dynamically asymmetric sphere on a rough horizontal plane under a general dissipative friction law. I combined analytical mechanics, constrained Lyapunov stability analysis, symbolic computation in Mathematica and scientific visualization in Python. I then extended the model to include a constant body-frame gyrostatic momentum and explored how it modifies the critical-value curves.

![General stationary motion](figures/general_motion.webp)

## Main results

- I derived stationary conditions and examined rotations about the principal inertia axes.
- For the non-gyrostat system, I evaluated the constrained second variation and recovered the stability criterion favoring the maximal-inertia axis under the assumptions of the dissipative model.
- I constructed energy–momentum bifurcation diagrams for the gyrostat extension and interpreted changes in the critical branches. A complete analytical classification of gyrostat stability was outside the scope of my thesis.

![Intermediate-axis gyrostat](figures/intermediate_axis.webp)

## Research materials

- [Research article and original figures](PROJECT_PAGE.md)
- [Thesis and defense slides (Google Drive)](https://drive.google.com/drive/folders/1us99HxnsIO1YNmA9EvneG2-BPNt3TWuD?usp=sharing)
- [Plotting conventions and limitations](PLOTTING_NOTES.md)

## Computational notebooks

| Notebook | Purpose |
|---|---|
| [nogyrostat.nb](notebooks/mathematica/nogyrostat.nb) | Symbolic model and perturbation calculations |
| [nogyrostat_coeff.nb](notebooks/mathematica/nogyrostat_coeff.nb) | Quadratic-form coefficients and principal minors |
| [gyrostat.nb](notebooks/mathematica/gyrostat.nb) | Symbolic investigations of the gyrostat extension |
| [gyrostat_coeff.nb](notebooks/mathematica/gyrostat_coeff.nb) | Working coefficient worksheet associated with the gyrostat extension |
| [gyr2.nb](notebooks/mathematica/gyr2.nb) | Exploratory bifurcation calculations and plotting |
| [bd.ipynb](notebooks/python/bd.ipynb) | General gyrostat, $g=0$ |
| [bdg.ipynb](notebooks/python/bdg.ipynb) | General gyrostat, $g=0.3$ |
| [bdg1.ipynb](notebooks/python/bdg1.ipynb) | Reference case and two axis-aligned gyrostat cases |

I used Mathematica 14.2 for symbolic calculations and exploratory plotting, and NumPy and Matplotlib for my final bifurcation diagrams. I successfully reevaluated all five Mathematica notebooks in December 2026. The Python code also passed a fresh-process execution check. These are original research working files; successful execution does not constitute independent mathematical validation.

### Running the notebooks

~~~sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
~~~

Open the Python notebooks in the indicated folder and select Restart Kernel and Run All. The original code saves figures in its working directory. For the Mathematica notebooks, open each file locally, restart the kernel and evaluate the notebook.

## Figure mapping

| Figure | Thesis figure | Defense slide | Python notebook |
|---|---|---|---|
| [General gyrostat, g=0](figures/gyrostat_g0.webp) | 6.1 | 18 | bd.ipynb |
| [General gyrostat, g=0.3](figures/gyrostat_g03.webp) | 6.2 | 19 | bdg.ipynb |
| [No gyrostat](figures/baseline.webp) | 6.3 | 21 | bdg1.ipynb |
| [Intermediate axis](figures/intermediate_axis.webp) | 6.4 | 22 | bdg1.ipynb |
| [Minimum axis](figures/minimum_axis.webp) | 6.5 | 23 | bdg1.ipynb |

## Notation and scope

I use the code symbol G for the third principal inertia C to avoid Mathematica’s built-in C symbol. The conserved projection G in the thesis is a separate quantity; in the Python plots it is denoted by g. For Figures 6.1–6.2, the numerical component order in my code is (3, 6.5, 10), not (10, 6.5, 3) as printed in the original thesis captions and defense slides. The comparative cases in Figures 6.3–6.5 use (3, 2, 1).

I selected plotting intervals to illustrate representative branches and used analytical admissibility thresholds, including $n\geq g^2$. My coordinate-clipping convention is documented in [plotting notes](PLOTTING_NOTES.md); I do not present these notebooks as a general-purpose bifurcation solver.

## Research context

My thesis continues earlier research by my supervisor, Ivan Ovsyannikov. The principal references include S. A. Chaplygin (1903), I. I. Ovsyannikov (2012) and A. Y. Moskvin (2009). I distinguish my undergraduate investigation from the foundational results on which it builds. Full references are provided in my thesis.

## Supervisor feedback

> Her work demonstrated a strong ability to move confidently between mathematical analysis, geometrical insight, and physical intuition.

— Ivan Ovsyannikov, my thesis supervisor, recommendation dated 29 May 2026.

*This excerpt comes from a private academic recommendation; I will obtain permission before making it publicly accessible.*
