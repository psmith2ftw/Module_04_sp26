# Module 5: Reaction Spontaneity and the Haber-Bosch Process
## Temperature-Dependent Thermodynamics and Process Optimization

---

## Overview

This module asks you to analyze how temperature governs the spontaneity of ammonia synthesis — one of the most consequential industrial processes in history — and to identify operating conditions that balance thermodynamic favorability against practical reaction rates. The analysis requires calculating thermodynamic properties across a wide temperature range (300–900 K), which is only practical using computational tools. A core objective of this module is building fluency with large-scale, systematic calculation: setting up a spreadsheet (or equivalent) correctly so that a computer handles a great deal of arithmetic work for us.

---

## Background

### The Reaction (Haber Process)

```
N₂(g) + 3 H₂(g) ⇌ 2 NH₃(g)
```

Ammonia synthesis underlies the fertilizer industry that feeds roughly half the global population (just think about that for a moment). Designing the Haber-Bosch reactor is not simply a matter of finding conditions under which the reaction proceeds — it requires reconciling two competing demands: thermodynamic favorability (which pushes toward low temperature) and practical reaction rate (which requires high temperature). Your analysis will reveal exactly why this tension exists and how it was resolved in practice.

### Heat Capacity, the Shomate Equation, and Why One Function Gives You Two Integrals

Thermodynamic properties like ΔH and ΔS depend on temperature because molecules store thermal energy differently at different temperatures. At low temperatures, only translational and rotational modes contribute meaningfully to heat capacity. As temperature rises, vibrational modes become increasingly active, and Cp increases. This behavior is continuous and smooth, which makes it well-suited to polynomial approximation.

The **Shomate equation** captures this empirically:

```
Cp(T) = a + bT + cT² + dT⁻²
```

The coefficients a, b, c, d are fit to experimental data and carry no fundamental theoretical interpretation — they are a practical description of observed behavior, accurate to better than 1% over typical engineering temperature ranges. The same approach underlies other engineering correlations (Antoine equation for vapor pressure, Andrade equation for viscosity) and reflects a broader engineering principle: a well-fit empirical model is often more useful than an imperfect theoretical one.

What makes the Shomate equation particularly powerful for this problem is that it simultaneously determines how **both** ΔH and ΔS change with temperature — through two different integrals of the same Cp function. This follows from two fundamental thermodynamic relationships: 
$ \Delta H(T) = \Delta H^{\circ}_{298} + \int_{298}^{T} \Delta C_p(T') \mathit{dT'}$ [Kirchhoff's Law] $

$\Delta S(T) = \Delta S_{298}^{\circ} + \int_{298}^{T}\Delta C_p(T')/T'  \mathit{dT'} $ [From dS = Cp/T dT] $



The second relation deserves brief comment. It is easy to conflate the **entropy of reaction** (ΔS°₂₉₈) with heat capacity, but they are distinct quantities. ΔS°₂₉₈ reflects the absolute difference in configurational and vibrational disorder between products and reactants at 298 K — it is fixed at standard conditions and comes from tabulated absolute entropies. Heat capacity, by contrast, describes how thermal energy is distributed within a substance as temperature changes. The connection is that *changes* in entropy with temperature are governed by Cp, via dS = Cp/T · dT. So while ΔS°₂₉₈ and Cp are conceptually separate, the Shomate polynomial encodes everything you need to propagate both ΔH and ΔS to any temperature of interest.

---

## Numerical Integration: The Trapezoidal Rule

The integrals above cannot be evaluated at a single temperature — they must be built up incrementally from 298 K to each target temperature. You will do this using the **trapezoidal rule**, which approximates the area under a curve as a sum of trapezoids:



$\int_{a}^{b} f(x) dx = \sum_i[f(x_i) + f(x_{i+1})]/2 \, \times \Delta x$


![Trapezoidal Integration](./figs/trap_integration.png)

For this problem, each trapezoid spans a 10 K temperature interval. The cumulative sum from 298 K up to a given temperature T gives the integral needed for ΔH(T) and ΔS(T). This numerical approach is standard practice in engineering — it generalizes to functions that cannot be integrated analytically and maps naturally onto the row-by-row structure of a spreadsheet.

A companion tutorial document provides step-by-step guidance for implementing this calculation in a spreadsheet, including formula structure, column layout, and a worked example. If you are comfortable in Python or MATLAB, you may implement the integration using arrays (numpy, pandas, etc.); however, calling a pre-built numerical integration library function (e.g., `scipy.integrate.quad`) is not permitted. The point is to implement the method, not to invoke it.

---

## What You Will Calculate

### Part 1: Standard Conditions (298 K)

Using tabulated standard enthalpies of formation and absolute entropies, calculate ΔH°₂₉₈, ΔS°₂₉₈, and ΔG°₂₉₈ for the reaction. These are your baselines for all subsequent calculations.

### Part 2: Temperature-Dependent Properties (300–900 K)

Using the Shomate equation and trapezoidal integration, calculate ΔCp(T), ΔH(T), ΔS(T), and ΔG(T) at 10 K intervals from 300 to 900 K (61 temperature points). Your computational setup should handle all 61 points through a single fill-down operation — if you find yourself entering formulas row by row, have a look at the tutorial in this repo.

### Part 3: Transition Temperature

Identify the temperature at which ΔG changes sign. This is the thermodynamic limit above which the reaction becomes non-spontaneous. Locate it from your data; linear interpolation between the bounding points will give a more precise estimate (the FORECAST function can help here)

### Part 4: Visualizations

Produce two plots:

1. **ΔG vs. Temperature** — spanning 300–900 K, with the ΔG = 0 boundary clearly indicated and spontaneous and non-spontaneous regions identified.

2. **ΔH(T) and T×ΔS(T) vs. Temperature** — showing both quantities on the same axes. The crossing point of these two curves corresponds to ΔG = 0 and provides mechanistic insight into *why* spontaneity is lost at high temperature.

![Thermodynamic trends](./figs/trends.png)

These figures should do analytical work in your report, not merely illustrate that you ran the calculation.

### Part 5: Kinetics vs. Thermodynamics Trade-off

Temperature affects not only ΔG but also reaction rate. As a useful rule of thumb, reaction rates approximately double for every 10 K increase in temperature:

```
Rate multiplier relative to 300 K = 2^(ΔT/10)
```

Use this relationship to quantify how much faster the reaction proceeds at several temperatures of interest (including near the transition temperature). Then recommend an operating temperature that balances thermodynamic favorability with a practically useful reaction rate. Justify your recommendation with your data.

---

## The Report

Your report should read as an engineering analysis of the Haber-Bosch problem — not as a demonstration that you completed each required step. A reader who knows nothing about the assignment structure should be able to follow your argument from the problem context through your computational approach to your conclusions. That means results, figures, and quantitative reasoning should appear where they serve the narrative, not in the order you happened to produce them.

A few specific expectations:

**Write for a professional audience.** Avoid pedagogical framing — your reader does not need to be told what the Kirchhoff equation is or why the trapezoidal rule works. What they need is your analysis and your conclusions.

**Interpret your visuals.** Figures that appear without commentary are not doing work. Each figure should be directly tied to a specific claim or observation in the text, and that connection should be made explicit. A caption is not a substitute for analysis.

**Cite what your data cannot support.** When you draw on background knowledge, contextual claims, or published operating conditions for the Haber-Bosch process, cite your sources. Your calculations establish ΔG and rates — everything else you assert needs a reference.

**Be concise.** A thorough analysis and a long report are not the same thing. Excessive length — particularly digressions, redundant explanation, or results presented without interpretation — will be penalized. Aim to say exactly what needs to be said.

---

## Academic Integrity

**You may:**
- Discuss approach and methodology with classmates
- Help each other debug spreadsheet formulas
- Use AI tools for proofreading and as a conceptual tutor

**You may not:**
- Share data values, calculations, or plots
- Copy or adapt another student's spreadsheet or report
- Submit work that is not your own

Your data packet is unique. Your numerical results will differ from your classmates' — this is intentional.
