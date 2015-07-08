This section describes only the core estimation and tractography features of ANIMA. For registration of diffusion models. please refer to the [registration page](https://github.com/Inria-Visages/Anima-Public/wiki/Registration-tools).

# Diffusion imaging

## DTI estimation and processing

### DTI estimation

DTI estimation is performed using two tools in ANIMA, implementing basic matrix-based DTI estimation and extrapolation.

_animaDTIEstimation_ takes as inputs a 4D DWI image, a set of gradient directions and b-values and estimates tensors at each voxel. Gradient directions may be in the medInria format (one line per gradient) or the bvec format. B-values may be specified using a single number or a text file (either one line for each volume b-value or a bval file). Estimated tensors may be degenerated in some places. In that case, the tool outputs either zero values or the degenerated tensors depending on the -K option.

**Note:** In all ANIMA tools, the tensors are stored using a 6-component vector image representing the upper diagonal part of the tensors. These values are stored in column-first order.

_animaDTIExtrapolate_ uses the output DTI and B0 images from _animaDTIEstimator_ and tries to fill the degenerated values from the neighboring correct tensor values. Hole filling is done by propagation, therefore a number of fill parameter is available to control the extension of filling (-n parameter).

### DTI scalar maps

### Log-Euclidean tools

## ODF estimation and processing

## Tractography