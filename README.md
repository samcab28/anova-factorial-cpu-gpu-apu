# ANOVA & 2^k Factorial Design — CPU vs GPU vs APU

**ANOVA y Diseño Factorial 2^k: evaluación del tiempo de sintetizado en arquitecturas CPU, GPU y APU**

📄 [Read the report (PDF, Spanish)](anova-factorial-cpu-gpu-apu.pdf)

A statistical evaluation of a hybrid CPU + integrated-GPU image-synthesis (ray tracing) algorithm that runs only on APUs, compared against CPU and discrete-GPU implementations. The analysis uses 1,800 measurements from a complete, balanced 3 × 5 × 2³ × 3 factorial design with five repetitions per cell, and was done entirely in **R**.

## Methods

- Full-factorial ANOVA with checks of normality and homoscedasticity.
- Outlier analysis and a Box-Cox power transformation.
- Identification of the embedded 2^k sub-design.
- Welch pairwise t-tests with Holm correction, per factor and per scenario.
- Proposed performance metrics and a critical review of the experimental protocol.

## Key results

- The APU beats the CPU in **116 of 120** scenarios (geometric-mean speedup **2.43×**).
- Against the discrete GPU it wins in only **81 of 120** and is significantly worse in **36**, all of low geometric complexity.
- The claim that the proposal is superior in general is **not supported** by the data.

## Reproduce

Requirements: R with Jupyter (IRkernel). Open `tarea2.ipynb` and run all cells. It reads `datos/Datos_tarea_2.txt` and writes the figures and LaTeX tables to `figuras/` and `tablas/`.

## Repository layout

```
datos/        raw measurements
tarea2.ipynb  full R analysis
figuras/      generated figures
tablas/       generated LaTeX tables
latex_code/   LaTeX source of the report (IEEEtran)
anova-factorial-cpu-gpu-apu.pdf   compiled report
```

## Author

Samir Cabrera — Costa Rica Institute of Technology
