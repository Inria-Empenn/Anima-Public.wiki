This part describes segmentation features in ANIMA. It, as of now, includes multiple sclerosis segmentation tools and graph-cut segmentation. Documentation and references coming soon

## Graph cut segmentation

## Multiple sclerosis lesions segmentation

We provide an implementation of one of the multiple sclerosis (MS) segmentation algorithms developed in the Visages team [1,2]. This method is based on a tissue classification of multiple channel images and uses graph cut to delineate T2 hyper-intense lesions. It takes as an input three modalities among T1, T2, DP and FLAIR as well as a brain mask.

**Example:** `animaGcStremMsLesionsSegmentation -m brain_mask.nii.gz -a 1 --rej 0.2 --min-fuzzy 1 --max-fuzzy 2 --intT2 3 --intFLAIR 2 --rb --ml 3 -i T1.nii.gz -j T2.nii.gz -l FLAIR.nii.gz --ini 2 -o lesion_seg.nii.gz --out-csf csf_seg.nii.gz --out-gm gm_seg.nii.gz --out-wm wm_seg.nii.gz --out-gc gc_seg.nii.gz`. This command line uses T1, T2 and FLAIR images as an input, as well as brain_mask.nii.gz as a skull-stripping mask and compute their GCEM segmentation. The parameters are as follows: 

* -a option specifies the type of algorithm (0 is STREM [1], 1 is GCEM [2]). 
* --rej : percentage of outliers rejection
* --min-fuzzy : minimal value for fuzzy rules
* --max fuzzy : maximal value for fuzzy rules
* --ml : minimal lesion size (mm3)
* --ini : initialization method (0: atlas, 1: based on DP, 2: based on FLAIR)
* -o : output lesion segmentation
* --out-csf : output CSF map
* --out-gm : output GM map
* --out-wm : output WM map

# References

1. Daniel García-Lorenzo, Sylvain Prima, Douglas Arnold, Louis Collins, Christian Barillot. _Trimmed-likelihood estimation for focal lesions and tissue segmentation in multisequence MRI for multiple sclerosis_. IEEE Transactions on Medical Imaging, 30 (8), pp.1455-67, 2011.
2. Daniel García-Lorenzo, Jérémy Lecoeur, Douglas Arnold, D. Louis Collins, Christian Barillot. _Multiple Sclerosis lesion segmentation using an automatic multimodal Graph Cuts_. 12th International Conference on Medical Image Computing and Computer Assisted Intervention, LNCS 5762, pp.584-591, 2009.
