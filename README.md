# Sectional Area Curve & LCB Calculator

A single-page tool that resamples a sectional area curve from body-plan stations (AP to FP, along LPP) onto evenly spaced LWL stations measured from the transom. It reports displacement and LCB, and can redistribute area in the fore and aft bodies so that LCB lands on a target value.

It is one HTML file with no dependencies, no build step and no network requests. Open `index.html` in a browser.

## Use

1. Enter LPP, LWL, the number of LWL strips, the number of LPP divisions and the water density.
2. Enter the area at the transom, then the body-plan table: area at AP, area at FP, and any intermediate stations. Intermediate stations are in LPP divisions (for example 0.25 or 9.75) and do not need to be evenly spaced. Pasting two columns from a spreadsheet replaces the intermediate rows.
3. Choose an interpolation method. PCHIP is the default.
4. Read LCB, displacement and the per-station table. Use the copy buttons or the CSV download to move the final area column into a spreadsheet.

The page loads with example data for a sample hull (LPP 141.34 m, LWL 145.58 m). Replace it with your own values.

## Interpolation

| Method | Behaviour |
| --- | --- |
| PCHIP | Monotone piecewise cubic. It does not overshoot the data, so a flat parallel midbody stays flat. Slopes follow Fritsch and Butland with three-point end conditions, as in SciPy's `PchipInterpolator`. |
| Natural spline | Natural cubic spline. It can overshoot between points, and the tool warns when it does. |
| Linear | Piecewise linear. |

The transom area is added as a point at x = 0, so the interpolant covers the full LWL even though AP sits (LWL − LPP) forward of the transom.

## Displacement and LCB

With h = LWL / N, LWL station i is at x = i·h from the transom, and LPP station s is at x = (LWL − LPP) + s·LPP / divisions.

Each strip k (from station k − 1 to station k) has area q<sub>k</sub> = (A<sub>k−1</sub> + A<sub>k</sub>) / 2 and arm (k − 0.5)·h − x<sub>ref</sub>, where x<sub>ref</sub> is the midship reference. Then:

- displacement = ρ · h · Σ q<sub>k</sub>
- LCB = Σ(q<sub>k</sub> · arm<sub>k</sub>) / Σ q<sub>k</sub>

LCB is measured from midship and is positive toward the FP. The midship reference is LWL/2 from the transom by default, or LPP/2 from AP if selected.

## Redistribution

When redistribution is on, the tool adds a smooth bump ΔA to the curve in a forward zone and, in fixed-volume mode, subtracts a scaled bump in an aft zone. Each bump is a sin² shape normalized to a peak of 1, with the peak position set between 0 and 1 of the zone.

Volume and moment are linear in A, so the amplitude needed for a target LCB has a closed-form solution and needs no iteration. Two modes are available:

- Fixed volume: the aft amplitude is scaled so displacement is unchanged.
- Forward only: only the forward bump is applied, so displacement changes.

Alternatively, enter the forward amplitude by hand and read the resulting LCB.

The Optimize button searches for zone limits and peak positions that put LCB on target while keeping the parallel midbody untouched, keeping the curve monotonic on each side of its peak, and staying within the ΔA limit. It uses a seeded random search followed by Nelder-Mead, so the same inputs give the same result. Three criteria are offered: smallest change in shape, balanced, and smoothest curve. The optimizer allows the final peak to exceed the original maximum by up to 0.3 percent. The parallel midbody is taken as the stations where the area is within 0.2 percent of the maximum.

## Checks

The page reports warnings when the ΔA limit is exceeded, when any final area is negative, when the final maximum exceeds the original, when the aft and forward zones overlap, and when the curve is not monotonic on either side of its peak.

Before release, the numerical core was checked as follows:

- PCHIP, natural spline and linear resampling match SciPy (`PchipInterpolator`, `CubicSpline` with natural boundary conditions, `numpy.interp`) to about 1e-14 on the example data.
- Displacement and LCB from the page match an independent NumPy calculation from the exported final areas.
- In all six combinations of fixed-volume and forward-only mode with the three criteria, the optimizer reached a target LCB of +1.0 m to within 1e-12 m on the example data.

## Limitations

- The tool works on the sectional area curve only. It does not model hull form, appendages or shell thickness, and it is not a substitute for hydrostatics software.
- Accuracy depends on the number of strips (trapezoidal rule) and on how well the body-plan points describe the curve.
- Redistribution changes the area curve, not the lines. The modified curve still has to be fitted back to a hull form.
- It has been tested in Chromium only. It uses `color-mix()` and the `inert` attribute, so it needs a current browser (roughly Chrome or Edge 111, Firefox 113, Safari 16.4 or later).

## Hosting

The application is hosted on Vercel with continuous
deployment through GitHub integration.

(https://csa-lcb-calculator.vercel.app/)

Every update to the main branch automatically triggers
a new production deployment.

## License

MIT. See [LICENSE](LICENSE).
