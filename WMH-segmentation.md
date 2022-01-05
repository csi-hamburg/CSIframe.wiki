# Pipeline description
This pipeline contains the preprocessing of the anatomical images for the WMH segmentation, the WMH segmentation (with choosing which algorithm to run) and the evaluation of the segmentations (if necessary - you need manual masks for this). Moreover, it contains a post-processing script which serves additional output after the segmentation itself.

The pipeline for the WMH segmentation contains several steps. It is important to know, that some scripts require the output of other scripts. Therefore, scripts are named numerically when they have a dependence. The scripts are the following:
- wmh_01_prep
- wmh_02_segment
- wmh_03_combine
- wmh_04_postproc
- wmh_threshold_finder_01
- wmh_threshold_finder_02

## Prerequisites
### Software
- fsl
- freesurfer
- mrtrix
- antsrnet

### Data
- a FLAIR image, without any preprocessing
- a preprocessed T1-image
- a brain mask in T1-space
- a warpfield from T1 to MNI-space
- an MNI template in two forms: 1) whole, and 2) brain-extracted. We used the [tpl-MNI152NLin2009cAsym templates from templateflow](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)
- freesurfer output (for this, run [Functional-MRI-processing](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing))
- if you want to use the bianca algorithm for the segmentation, you need additional input (see below)

# Applied commands
## preprocessing



# Output