## Image arithmetic

_animaImageArithmetic_ allows you to add, subtract, multiply or divide images either by a constant or another image. It relies on ITK filters.

Example: `animaImageArithmetic -i Image1.nii.gz -s Image2.nii.gz -o Diff.nii.gz` computes Image1 - Image2 into the result image Diff.nii.gz.

## Image collapse

_animaCollapseImage_ is a simple tool for converting a vector image (e.g. 3D vector file) into a (N+1)D image (e.g. a 4D scalar image).

## Images concatenation

_animaConcatenateImages_ takes several images and concatenates them into an (N+1)D image. Options allow to set the origin and spacing of the new dimension, as well as an optional base (N+1)D volume to which the additional images will be concatenated.

Example: `animaConcatenateImages -i Addon1.nii.gz -i Addon2.nii.gz -b Base.nii.gz -o Data.nii.gz` will concatenate Base, Addon1 and Addon2 into a single (N+1)D image on the last dimension.

## Image vectorization

_animaVectorizeImages_ takes several ND scalar volumes and outputs a single ND vector image. It can also take a text file listing several volumes as the input.

Example: `animaVectorizeImages -i Image1.nii.gz -i Image2.nii.gz -o VectImage.nii.gz` will create a vector image with vector dimension 2, where the first dimension will contain Image1 and the second Image2.

## Connected components

## Image conversion

## Image cropping

## Dice score computation

## Image smoothing

## Image masking

## Morphological operations

## Image thresholding