## Image arithmetic

_animaImageArithmetic_ allows you to add, subtract, multiply or divide images either by a constant or another image. It relies on ITK filters.

**Example:**
`animaImageArithmetic -i Image1.nii.gz -s Image2.nii.gz -o Diff.nii.gz` computes Image1 - Image2 into the result image Diff.nii.gz.

## Image collapse

_animaCollapseImage_ is a simple tool for converting a vector image (e.g. 3D vector file) into a (N+1)D image (e.g. a 4D scalar image).

## Images concatenation

_animaConcatenateImages_ takes several images and concatenates them into an (N+1)D image. Options allow to set the origin and spacing of the new dimension, as well as an optional base (N+1)D volume to which the additional images will be concatenated.

**Example:**
`animaConcatenateImages -i Addon1.nii.gz -i Addon2.nii.gz -b Base.nii.gz -o Data.nii.gz` will concatenate Base, Addon1 and Addon2 into a single (N+1)D image on the last dimension.

## Image vectorization

_animaVectorizeImages_ takes several ND scalar volumes and outputs a single ND vector image. It can also take a text file listing several volumes as the input.

**Example:**
`animaVectorizeImages -i Image1.nii.gz -i Image2.nii.gz -o VectImage.nii.gz` will create a vector image with vector dimension 2, where the first dimension will contain Image1 and the second Image2.

## Connected components

_animaConnectedComponents_ computes connected components from a binary image. Optionally, it may take a minimal component size, under which the components will be removed.

## Image conversion

_animaConvertImage_ serves several roles: it can display information on an image, reorient it and write it to another file format.

**Example:**
`animaConvertImage -i Image.nii.gz -I -R CORONAL -o Image_Coronal.nrrd` reorients the image in the coronal plane, displays its information (-I) and saves the result in a NRRD file.

## Image cropping

_animaCropImage_ extracts a sub-volume from an image using the ITK ExtractImageFilter. The lower case arguments(x<xindex>, y<yindex>, z<zindex>, t<tindex>) are the starting indexes of the input region to keep. The default value is 0. The upper case arguments (X<xsize>, Y<ysize>, Z<zsize>, T<tsize>) are the sizes of the input region to keep. The default value is the largest possible size given the corresponding indexes.

If you give arguments size of zero the corresponding dimension will be collapsed.

**Example:**
For a 4D image 4x4x4x4, the arguments `--xindex 1 --zindex 1 --zsize 2 --tindex 3 --tsize 0` will result in an image 3x4x2 where the x dim corresponds to [1,2,3] of the input, y[0,3], zindex[1,2] and tindex is collapsed, only the last sequence has been kept.

## Dice score computation

_animaDiceMeasure_ computes the Dice score between two labeled segmentations. For binary images, it computes the Dice or Jaccard scores. For multi-labeled images, it either outputs the individual label scores or the total overlap score as in Klein et al. [1] (-T option).

**[1] Klein, A, Andersson, J, Ardekani, BA, Ashburner, J, Avants, B, Chiang, M-C, Christensen, GE, Collins, DL, Gee, J, Hellier, P, Song, JH, Jenkinson, M, Lepage, C, Rueckert, D, Thompson, P, Vercauteren, T, Woods, RP, Mann, JJ, Parsey, RV. _Evaluation of 14 nonlinear deformation algorithms applied to human brain MRI registration. **
**_NeuroImage_. 46(3): 786-802. 2009.**

## Image smoothing

_animaImageSmoother_ simply applies Gaussian smoothing with a specific sigma value to an image using Young - Van Vliet's recursive smoothing filter implemented in ITK [2].

**[2] Irina Vidal-Migallón, Olivier Commowick, Xavier Pennec, Julien Dauguet, Tom Vercauteren. _GPU & CPU implementation of Young - Van Vliet's Recursive Gaussian Smoothing Filter_. Insight Journal (ITK), 2013, pp.16**

## Image masking

_animaMaskImage_ simply takes an image and a binary mask and applies the mask to the input image.

## Morphological operations

_animaMorphologicalOperations_ computes usual morphological operations (erosion, dilation, opening, closure), with a specified radius expressed in millimeters. 

## Image thresholding

_animaThrImage_ thresholds an image, using one or several thresholds. 

**Example:**
`animaThrImage -i Image.nii.gz -t 0.5 -u 1.5 -o BinaryImage.nii.gz` thresholds the input Image.nii.gz to keep only voxels whose values are between 0.5 and 1.5.