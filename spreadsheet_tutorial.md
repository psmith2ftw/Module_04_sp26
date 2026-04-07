# Module 5 Companion: Spreadsheet Implementation Tutorial
## Numerical Integration of Temperature-Dependent Thermodynamic Properties

---

## Before You Begin

This document walks through one approach to implementing the trapezoidal integration in a spreadsheet. It is a suggestion, not a requirement — if you are comfortable with the logic, organize your workbook however makes sense to you. If you prefer Python or MATLAB, you are welcome to use arrays (numpy, pandas, etc.); just implement the trapezoidal rule directly rather than calling a library integration function.

What follows assumes Microsoft Excel, but the logic translates directly to Google Sheets or LibreOffice Calc.

---

## Spreadsheet Layout

A clean organizational strategy is to divide your workbook into two regions: an **input area** at the top (rows 1–20) where you enter Shomate coefficients and standard thermodynamic values, and a **calculation table** below (rows 21 onward) where all temperature-dependent quantities are computed.

### Input Area (Rows 1–20)

Enter your Shomate coefficients for each species in a clearly labeled block. For example:

| | A | B | C | D | E |
|---|---|---|---|---|---|
| 1 | Species | a | b | c | d |
| 2 | N₂ | ... | ... | ... | ... |
| 3 | H₂ | ... | ... | ... | ... |
| 4 | NH₃ | ... | ... | ... | ... |

Also include cells for your standard values: ΔH°₂₉₈ (kJ/mol), ΔS°₂₉₈ (J/mol·K), and ΔG°₂₉₈ (kJ/mol), computed from Part 1.

Using **named ranges** or **absolute references** for these cells will make your calculation table much easier to write and debug.

### Calculation Table (Rows 21 onward)

**Row 21:** Column headers  
**Row 22:** T = 298 K (baseline row — no integration yet, just Shomate Cp values and standard properties)  
**Rows 23–82:** T = 308, 318, …, 900 K (the 61 integration rows)

Suggested column layout:

| Col | Quantity | Units |
|-----|----------|-------|
| A | Temperature | K |
| B | Cp(N₂) | J/(mol·K) |
| C | Cp(H₂) | J/(mol·K) |
| D | Cp(NH₃) | J/(mol·K) |
| E | ΔCp(T) | J/(mol·K) |
| F | ΔCp(T)/T | J/(mol·K²) |
| G | Trapezoid area — ΔH | J/mol |
| H | Trapezoid area — ΔS | J/(mol·K) |
| I | ΔH(T) cumulative | kJ/mol |
| J | ΔS(T) cumulative | J/(mol·K) |
| K | T×ΔS(T) | kJ/mol |
| L | ΔG(T) | kJ/mol |

---

## Formula Walkthrough

### Temperature Sequence (Column A)

In A22:
```
=298
```

In A23 and filled down:
```
=A22+10
```
Or equivalently, using ROW():
```
=298+10*(ROW()-22)
```
Either approach generates 298, 308, 318, …, 900 K automatically.

---

### Shomate Cp (Columns B, C, D)

The Shomate equation as used in NIST tables applies a specific scaling convention:

```
Cp(T) = a + b·(T/1000) + c·(T/1000)² + d·(T/1000)⁻²
```

**Note:** NIST Shomate tables express T in Kelvin but scale the polynomial terms by 1000, so b, c, and d are not used at face value. Watch this carefully — it is the most common source of Cp errors.

For N₂ in cell B22 (with coefficients in B2:E2):
```
=$B$2 + $C$2*(A22/1000) + $D$2*(A22/1000)^2 + $E$2*(A22/1000)^(-2)
```

Use absolute references (`$B$2`, etc.) so that when you fill this formula down through all 61 rows, it continues to point to the same coefficient cells. The temperature reference (A22) should remain relative so it updates correctly.

Write analogous formulas in columns C and D for H₂ and NH₃.

---

### Reaction Heat Capacity — ΔCp (Column E)

Apply stoichiometry:
```
=2*D22 - (B22 + 3*C22)
```

This should be negative throughout your temperature range (ammonia synthesis reduces the number of moles of gas, and products have lower total Cp than reactants).

---

### ΔCp/T (Column F)

Needed for the entropy trapezoid:
```
=E22/A22
```

---

### Trapezoid Areas (Columns G and H)

These columns calculate the area of each trapezoid between adjacent rows. Because each trapezoid requires two adjacent rows, **start in row 23** (the first row below the 298 K baseline).

**ΔH trapezoid (G23):**
```
=0.5*(E22+E23)*(A23-A22)
```

**ΔS trapezoid (H23):**
```
=0.5*(F22+F23)*(A23-A22)
```

Fill both formulas down through row 82. Leave G22 and H22 empty (or zero) — there is no trapezoid above the baseline row.

---

### Cumulative ΔH(T) (Column I)

In I22 (the 298 K baseline):
```
=<cell containing ΔH°₂₉₈>
```

In I23 and filled down:
```
=$I$22 + SUM($G$23:G23)
```

The key here is the **expanding range**: `$G$23:G23` has its starting row anchored but its ending row free. As you fill down, it becomes `$G$23:G24`, `$G$23:G25`, and so on — accumulating all trapezoid contributions from 298 K to the current temperature.

Convert to kJ/mol (divide by 1000) either here or when calculating ΔG.

---

### Cumulative ΔS(T) (Column J)

Same structure as column I, using the H column trapezoids:

In J22:
```
=<cell containing ΔS°₂₉₈>
```

In J23 and filled down:
```
=$J$22 + SUM($H$23:H23)
```

Units remain J/(mol·K).

---

### T×ΔS(T) (Column K)

Converts the entropy term to energy units for direct comparison with ΔH:
```
=A22*J22/1000
```

Units: kJ/mol.

---

### ΔG(T) (Column L)

```
=I22 - K22
```

Both I and K should be in kJ/mol at this point. Verify your unit handling is consistent — a factor-of-1000 error here is the most common final-step mistake.

---

## Worked Example: T = 500 K

Before filling down all 61 rows, it is worth manually checking one intermediate temperature to confirm your formulas are correct.

**Step 1: Cp for each species at 500 K**

Using N₂ coefficients (a = 28.98, b = −1.571, c = 0.808, d = −2.871):
```
Cp(N₂) = 28.98 + (−1.571)(0.500) + (0.808)(0.500)² + (−2.871)(0.500)⁻²
        = 28.98 − 0.786 + 0.202 − 11.484
```
*Wait — check the d term. With T/1000 = 0.5:*
```
d·(T/1000)⁻² = −2.871 × (0.5)⁻² = −2.871 × 4 = −11.484
```
This would give an unrealistically low Cp. Verify the NIST Shomate form in your data packet — coefficient conventions vary across sources. This is exactly the kind of check that prevents systematic errors across all 61 rows.

**Step 2: ΔCp at 500 K**

Once Cp values for all three species are confirmed:
```
ΔCp(500K) = 2·Cp(NH₃) − [Cp(N₂) + 3·Cp(H₂)]
```

For your data, this should be a negative value (approximately −40 to −50 J/(mol·K) is typical for this reaction at mid-range temperatures).

**Step 3: One trapezoid contribution to ΔH**

For the interval 490 → 500 K:
```
Area = ½ × [ΔCp(490K) + ΔCp(500K)] × 10 K
```

This single value (in J/mol) will be a small negative number. The cumulative sum of all such areas from 298 K onward gives the integral term in Kirchhoff's Law.

**Step 4: Sanity check**

At 298 K, your cumulative ΔH should equal ΔH°₂₉₈ exactly (since no integration has occurred). At higher temperatures, ΔH should become slightly less negative (ΔCp is negative, so the integral subtracts from the already-negative ΔH°). If ΔH is growing more negative with temperature, your ΔCp sign is wrong.

---

## Quality Control Checks

Before moving to analysis, verify:

- ΔG at 298 K matches your hand-calculated Part 1 value (within rounding)
- All Cp values are physically reasonable (roughly 20–50 J/(mol·K) for diatomics and triatomics in this temperature range)
- ΔCp is consistently negative across the full temperature range
- ΔH becomes slightly less negative as temperature increases
- ΔS becomes slightly less negative (or increases) as temperature increases
- ΔG starts negative at 300 K and becomes positive before 900 K

If any of these checks fail, debug before proceeding — errors propagate through the cumulative sums and will corrupt your entire analysis.

---

## Common Formula Pitfalls

**Shomate scaling:** The b, c, and d terms are scaled by powers of 1000. Using them at face value (without dividing T by 1000) will give Cp values that are orders of magnitude wrong.

**Absolute references for coefficients:** If your Shomate coefficients are stored in rows 2–4, use `$B$2` not `B2` when referencing them in your calculation table. Failing to anchor these will cause the formula to drift to wrong cells as you fill down.

**Cumulative sum anchoring:** The expanding-range SUM (e.g., `SUM($G$23:G23)`) must have its start row anchored. If both ends are anchored (e.g., `SUM($G$23:$G$23)`), every row will show the same value. If neither end is anchored, the range will drift off target.

**Trapezoid start row:** The trapezoid columns (G and H) must start in row 23, not row 22. Row 22 is the 298 K baseline — there is no prior row to form a trapezoid with.

**Unit consistency:** Keep track of J vs. kJ throughout. ΔH is most naturally accumulated in J/mol (since Cp is in J/(mol·K)) and then converted to kJ/mol for the ΔG calculation. Mixing units in the ΔG formula will produce results that are off by a factor of 1000.
