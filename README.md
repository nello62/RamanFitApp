# RamanFitApp

MATLAB app (App Designer, single window) for fitting experimental Raman,
IR, or UV-Vis spectra with sums of peak lineshapes — baseline
subtraction, smoothing, and normalization as optional preprocessing
steps.

Works on **experimental** data (real measurements), not quantum-chemistry
results.

## Requirements

- MATLAB with **Optimization Toolbox** (`lsqcurvefit`, the fit engine)
- **Signal Processing Toolbox** (`sgolayfilt`, Savitzky-Golay smoothing)
- No dependencies outside MATLAB: every helper function
  (`gausslor.m`, `backcor.m`, `airPLS.m`, `snip.m`, `apls.m`, `readdpt.m`,
  `readspc.m`, `readwdf.m`) ships in this same folder.

## Quick start

```matlab
RamanFitApp()              % empty window, then "Load spectrum..."
RamanFitApp('spectrum.txt') % load a file immediately
```

## Features

- **Spectrum type** (File tab): Raman, IR, or UV-Vis — selects the axis
  wording (`Raman shift`/`Wavenumber (cm^-1)`, or `Wavelength (nm)`/
  `Photon energy (eV)` for UV-Vis) used throughout the plot and status
  messages. A labeling preference only: it does not convert the loaded
  x data, which must already be in the units the dropdown names.
- Reads `.txt`/`.csv`/`.dat` (plain columns, including "wide" multi-column
  files where each extra column is its own spectrum sharing column 1's
  x axis), `.dpt` (OPUS/Bruker), `.spc` (Galactic/GRAMS binary,
  also used by Jobin-Yvon/Horiba systems), and `.wdf` (Renishaw WiRE
  binary) — the latter two are Raman-instrument formats. Optionally,
  an **Import range** (File tab) discards points outside a chosen x
  window at load time instead of loading the whole file — useful for a
  large file or one where only a sub-band is needed.
- Cosmic-ray spike removal (Whitaker-Hayes modified Z-score method).
- Baseline subtraction: **backcor**, **airPLS**, **SNIP**, or **APLS**;
  for UV-Vis spectra, also a **scattering power-law** background
  (`A·x^-n`, e.g. Rayleigh `n=4`) with an optional constant offset,
  exponent either fixed or fit together with the amplitude. **Apply
  baseline to all spectra** computes and subtracts it fresh for every
  other loaded spectrum too (not copied from the active one).
- Savitzky-Golay smoothing and normalization (max=1 / area=1).
- Peak shapes: Gaussian, Lorentzian, Pseudo-Voigt, Fano, Pearson VII,
  True Voigt — mixable per fit, each with optional per-parameter Fix and
  Min/Max bounds.
- Peak markers on the plot are draggable (position + height, and FWHM),
  with a live curve preview and numeric labels.
- Light/dark plot theme, and a choice of peak color palettes (default,
  colorblind-safe, parula, turbo, HSV).
- X-axis calibration against one or more reference peaks (constant shift,
  or a linear fit for two or more points).
- Peak ratio calculator (e.g. D/G band ratio): pick any two fitted peaks
  and compare their Area or Height.
- Per-parameter error estimates (linearized covariance from the fit's
  Jacobian), live chi-square during the fit, and a Stop-fit button.
- Multiple spectra can be loaded at once and switched between via the
  "Spectra:" selector, each keeping its own peaks/results/fit state.
  "Save session..."/"Load session..." persist and restore the whole
  in-progress workspace; "New session (clear all)" resets everything to
  start a fresh batch.
- Export: results table as CSV (single spectrum), or combined across
  every loaded spectrum as **both** CSV and `.mat` in one go (no format
  to pick — "Export all results..." always writes both), PDF/PNG
  figure, and a `.mat` file ("Save data..." for the active spectrum, or
  "Export all results..." for every loaded one) with the experimental
  data (both the full file and just the selected analysis range), the
  baseline most recently subtracted, the baseline-subtracted data, the
  total fitted curve, and every fitted peak's parameters (+ errors).

See [`MANUAL.md`](MANUAL.md) for the full user manual.

## License

See [`LICENSE`](LICENSE) if present; otherwise all rights reserved by the
author pending an explicit license choice.
