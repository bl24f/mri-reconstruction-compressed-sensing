# MRI Reconstruction Using Compressed Sensing

## Overview
Implemented a compressed sensing pipeline to reconstruct brain MRI 
images from undersampled k-space data, achieving a 4x reduction in 
scan time while maintaining diagnostic image quality.

Built for Computational Probabilistic Modeling (FSU, Spring 2026).

## Tools & Technologies
- Python (NumPy, SciPy, PyWavelets)
- ISTA & FISTA optimization algorithms
- DB4 Wavelet Transform
- Evaluation metrics: PSNR, SSIM, RMSE

## What I Did
- Modeled MRI acquisition as a compressed sensing problem using 
  variable-density random k-space undersampling
- Implemented ISTA and FISTA algorithms from scratch, achieving 
  O(1/k²) convergence with FISTA vs O(1/k) with ISTA
- Applied DB4 wavelet coefficients as the sparse representation 
  of the MRI image
- Evaluated reconstruction quality at 25% sampling rate — 
  maintaining diagnostic quality at 4x scan time reduction

## Key Results
- FISTA converged significantly faster than ISTA due to momentum term
- Diagnostic image quality preserved at 25% of standard k-space sampling
- Quantitative evaluation using PSNR, SSIM, and RMSE metrics

## Limitations & Lessons Learned
- Pipeline tested on a single brain tumor MRI image — broader 
  validation across datasets would strengthen the findings
- Motion artifacts (heartbeat, breathing) were not modeled — 
  a real cardiac MRI pipeline would need to account for this
- Future improvement: compare Coiflet vs DB4 wavelets as the 
  sparsifying transform

## Files
| File | Description |
|------|-------------|
| `compressed_sensing_mri.py` | Main pipeline implementation |
| `MRI_Reconstruction_Paper.pdf` | Full research paper |
