# Exoplanet Detection & Characterization: Kepler-10b

A computational astrophysics project analyzing photometric light curve data from NASA's Kepler Space Telescope to detect and characterize the exoplanet **Kepler-10b** using the **Transit Method**.

## Methodology & Tools
- **Language & Libraries:** Python, `Lightkurve`, `NumPy`, `Matplotlib`
- **Data Cleaning:** Detrended raw flux data and removed outliers to isolate transit signals.
- **Periodogram Analysis:** Applied the **Box Least Squares (BLS)** algorithm to identify periodic brightness dips.
- **Phase Folding:** Folded the light curve at the peak period to confirm the planetary transit shape and calculate transit depth.

## Key Results
- **Orbital Period:** ~0.8380 days (~20 hours)
- **Transit Depth:** ~0.000092 (92 ppm)
- **Estimated Planetary Radius:** ~1.11 Earth Radii (using single-quarter Kepler data)
