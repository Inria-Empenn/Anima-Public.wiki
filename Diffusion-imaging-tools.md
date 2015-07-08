This section describes only the core estimation and tractography features of ANIMA. For registration of diffusion models. please refer to the [registration page](https://github.com/Inria-Visages/Anima-Public/wiki/Registration-tools).

# Diffusion imaging

## DTI estimation and processing

### DTI estimation

DTI estimation is performed using two tools in ANIMA, implementing basic matrix-based DTI estimation and extrapolation.

`animaDTIEstimator` takes as inputs a 4D DWI image, a set of gradient directions and b-values and estimates tensors at each voxel. Gradient directions may be in the medInria format (one line per gradient) or the bvec format. B-values may be specified using a single number or a text file (either one line for each volume b-value or a bval file). Estimated tensors may be degenerated in some places. In that case, the tool outputs either zero values or the degenerated tensors depending on the -K option.

**Note:** In all ANIMA tools, the tensors are stored using a 6-component vector image representing the upper diagonal part of the tensors. These values are stored in column-first order.

`animaDTIExtrapolate` uses the output DTI and B0 images from `animaDTIEstimator` and tries to fill the degenerated values from the neighboring correct tensor values. Hole filling is done by propagation, therefore a number of fill parameter is available to control the extension of filling (-n parameter).

### DTI scalar maps

`animaComputeDTIScalarMaps` computes the usual fractional anisotropy (FA) and apparent diffusivity coefficient (ADC) maps from a tensor image. ADC map output is required, FA is optional.

### Log-Euclidean tools

These tools implement Arsigny et al. log and exponential maps on tensors:

[1] Vincent Arsigny, Pierre Fillard, Xavier Pennec, and Nicholas Ayache. _Log-Euclidean Metrics for Fast and Simple Calculus on Diffusion Tensors_. Magnetic Resonance in Medicine, 56(2):411-421, August 2006.

`animaLogTensors` computes the log map of tensors. The -S option switches between the vector representation and matrix representation of the log (sqrt(2) scaling factor on non diagonal terms).

`animaExpTensors` computes the exponential map of log-vectors. The -S option is the equivalent of the one in `animaLogTensors`: it divides non diagonal values by sqrt(2).

## ODF estimation and processing

In all ANIMA tools, the ODFs are represented in the real spherical harmonics basis proposed by Descoteaux et al. in [2]. Coefficients are stored in vector images as explained in that publication.

[2] Descoteaux, M., Angelino, E., Fitzgibbons, S., Deriche, R. _Regularized, Fast, and Robust Analytical Q-Ball Imaging_. Magnetic Resonance in Medicine 58, 497–510, 2007.

### ODF estimation

`animaODFEstimator` estimates ODFs at each voxel using one of two estimation methods: (1) Descoteaux et al. [2] with or without regularization, with or without ODF spherical deconvolution [3], and (2) Aganj et al. [4] providing naturally normalized ODFs at each voxel. The amount of ODF spherical deconvolution may be specified with the -s parameter, the estimation method with -R. 

[3] Descoteaux M, Deriche R, Knösche TR, Anwander A. _Deterministic and probabilistic tractography based on complex fibre orientation distributions_. IEEE Transactions on Medical Imaging, 28(2):269-86, 2009.

[4] Iman Aganj, Christophe Lenglet, Guillermo Sapiro, Essa Yacoub, Kamil Ugurbil, Noam Harel. _Reconstruction of the orientation distribution function in single‐and multiple‐shell q‐ball imaging within constant solid angle_. Magnetic Resonance in Medicine, 64(2):554-566, 2010.

**Example:**
`animaODFEstimator -i DWI.nii.gz -o ODF.nii.gz -g grads.bvec -k 6 -R` estimates ODFs of order 6 from DWI.nii.gz using Aganj et al. method.

### Generalized FA

`animaGeneralizedFA` computes the generalized fractional anisotropy from an image of ODFs stored in our format.

## Tractography