# Plotting conventions and verification

- Mathematica and Python use `G` for the third inertia (mathematical $C$); this is distinct from the integral of motion.
- General gyrostat examples use the inertia tuple (3, 6.5, 10), as confirmed by the author. The defense slides reverse this tuple.
- Plotting intervals were selected for representative visualizations; the author reports comparison with literature parameter sets.
- A diagnostic run of the original Python code with instrumentation counted samples below each `np.maximum` threshold. In `bdg.ipynb`, cell index 1, the blue branch has 13,004 of 50,000 samples altered in each coordinate. In `bdg1.ipynb`, the baseline rays each have one of 500 samples altered in each coordinate. The gyrostat examples also modify substantial numbers of samples. These counts are per coordinate, not counts of distinct plotted points or visible artifacts.
- Coordinate-wise clipping projects points onto threshold lines rather than discarding inadmissible parameter values. It can introduce artificial horizontal or vertical segments. The physical admissibility and visible effects of these segments have not been established. A future plotting revision should use branch-specific admissibility masks and analytic endpoints, with comparison to the thesis and reference literature.
- Original notebooks and figures are retained unchanged as archival research material; execution success is not a proof of mathematical correctness.


The author confirms that the coordinate thresholds originate from analytically derived restrictions on the admissible energy–momentum values, including $n\geq g^2$, rather than purely aesthetic choices. Coordinate-wise clipping is the original visualization convention used to represent those bounds; it is not generally equivalent to a branch-specific domain mask. Exact agreement of clipped segments with the analytical bifurcation set has not been independently verified.
