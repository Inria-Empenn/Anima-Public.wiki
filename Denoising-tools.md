## Noise generation

### Gaussian noise

`animaGaussianNoiseGenerator` adds Gaussian noise to a scalar image with zero mean and user specified variance (in percents of a reference value or of the average signal).

**Example:**
`animaGaussianNoiseGenerator -i Image.nii.gz -o OutImage.nii.gz -v 0.1` adds 10% of Gaussian white noise (relative to the average signal) to Image.nii.gz.

### Rician and non-central Chi noise

`animaNonCentralChiNoiseGenerator` adds non-central Chi noise to a scalar image with a user specified number of coils. Using 1 as the number of coils will add Rician noise. 

**Example:**
`animaNonCentralChiNoiseGenerator -i Image.nii.gz -o OutImage.nii.gz -c 1 -s 0.1` adds Rician noise (standard deviation of 10% relative to the average signal) to Image.nii.gz.

## NL-Means Denoising

NL-Means denoising is an implementation of the two papers from the team to denoise images corrupted by Gaussian [1] or Rician noise [2].

### NL-Means for scalar images

`animaNLMeans` implements patch-based denoising for scalar images, considering it as a single image without a temporal dimension. It includes all parameters described in [1], including patch half size (real size being 2N+1), patch half search neighborhood, beta parameter for weighting, ... One can choose between [1] and [2] with the -W option.

**Example:**
`animaNLMeans -i Image.nii.gz -o OutImage.nii.gz -W 1 -b 0.5` performs denoising of Image.nii.gz with the default parameters, a beta parameter of 0.5 and assuming Rician noise.

### NL-Means for images with a temporal dimension

`animaNLMeansTemporal` works in the same way as _animaNLMeans_ except that it considers the last dimension of the input image as a temporal dimension and therefore processes each temporal volume independently (useful e.g. for DWI images).

# References

1. Pierrick Coupé, Pierre Yger, Sylvain Prima, Pierre Hellier, Charles Kervrann, Christian Barillot. _An optimized blockwise nonlocal means denoising filter for 3-D magnetic resonance images_. IEEE Transactions on Medical Imaging. 27(4): 425-441. 2008.
2. Nicolas Wiest-Daesslé, Sylvain Prima, Pierrick Coupé, Sean Patrick Morrissey, Christian Barillot. _Rician noise removal by non-Local Means filtering for low signal-to-noise ratio MRI: applications to DT-MRI_. 11th International Conference on Medical Image Computing and Computer-Assisted Intervention. Springer, 5242 (Pt 2), pp.171-179, 2008.
