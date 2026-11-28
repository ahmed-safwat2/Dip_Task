# Wavelet Transform Image Denoising

Digital Image Processing section task: remove noise from an image with the 2D Wavelet Transform and compare it with the Fourier (FFT) low-pass filter.

## What the notebook does
1. Loads the standard `camera` image from scikit-image (no upload needed).
2. Adds Gaussian noise (sigma = 0.08).
3. Denoises with PyWavelets (`db4`, 2D DWT): soft and hard thresholding, VisuShrink threshold.
4. Compares decomposition levels 1 to 5.
5. Compares against ideal and Gaussian FFT low-pass filters.
6. Reports PSNR and SSIM, with before/after figures and residuals.
7. Optional cell: set `USE_OWN_IMAGE = True` to run on your own image.

## Run
Open `Wavelet-Denoising-DIP.ipynb` in Google Colab and choose Runtime > Run all.
Locally: `pip install PyWavelets scikit-image scipy matplotlib pandas`, then run the notebook.

## Results (sigma = 0.08)
| Method | PSNR (dB) | SSIM |
|---|---|---|
| Noisy | 22.24 | 0.361 |
| FFT low-pass (Gaussian, D0 = 100) | 27.90 | 0.660 |
| Wavelet (soft, level 3, 0.3 x universal threshold) | 28.10 | 0.700 |

The wavelet result is slightly better than the best-tuned FFT filter. Settings for both were picked using the clean image, so this is a best-case comparison.

Figures are saved in `results/`.

