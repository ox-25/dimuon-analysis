# dimuon-analysis
Reconstructing dimuon resonances from CMS Open Data in MATLAB

## Data

- Source: Events with two muons from 2010: https://opendata.cern.ch/record/303
- File: `data/dimuon.csv`
- Use of this data follows the CERN Open Data license and terms.

## Requirements

- MATLAB R2021a or later (or compatible version)

## How to run

1. Open `src/dimuon_analysis.m` in MATLAB.
2. Make sure `dimuon.csv` is in the working directory (or update the path in `readtable`).
3. Run the script.
4. The script reads data, selects opposite-charge muons with M >= 2 GeV, plots the spectra, and performs Gaussian fits.

## Physical principle

A dimuon pair has total four-momentum `P^mu = p1^mu + p2^mu`. Its invariant mass is

`M = sqrt((p1 + p2)^2) = sqrt((E1+E2)^2 - |p1+p2|^2)`.

If the pair comes from a parent resonance `X -> mu+ mu-`, energy-momentum conservation gives `p_X^mu = p1^mu + p2^mu`, so `M = m_X`. Resonant particles appear as peaks at fixed M; continuous processes form a smooth background, and finite detector resolution broadens peaks approximately as Gaussians.

## Results

Five peaks are reconstructed from the fitted spectra:

| Peak | Fitted mass (GeV) | Sigma (GeV) | Reference | Deviation |
|---|---:|---:|---|---:|
| 1 | 3.0922 | 0.0348 | J/psi (3.0969) | -0.15% |
| 2 | 3.6839 | 0.0300 | psi(2S) (3.6861) | -0.06% |
| 3 | 9.4491 | 0.0775 | Upsilon(1S) (9.4603) | -0.12% |
| 4 | 10.0414 | 0.0300 | Upsilon(2S) (10.0233) | +0.18% |
| 5 | 90.8628 | 2.0680 | Z boson (91.1876) | -0.36% |

All five reconstructed peaks match known resonances within about 0.4%. No new particle is claimed in this dataset.

## Figures

![Full spectrum](figures/full_spectrum.png)
![Region 1 fit](figures/first_region_fitted.png)
![Region 2 fit](figures/second_region_fitted.png)
![Region 3 fit](figures/third_region_fitted.png)

## Notes and limitations
- The analysis is a learning reconstruction, not a full CMS analysis.

## License

- Code: MIT License (see `LICENSE`).
- Data: CERN Open Data license and terms.
