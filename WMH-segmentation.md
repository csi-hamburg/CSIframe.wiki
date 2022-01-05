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
## Preprocessing - wmh_01_prep
Anatomy of this script:
1) The first part contains the main preprocessing steps
2) Part 2 creates an ultimate white matter mask, with which we can later filter all lesions. This part is a big, ugly monster, but necessary. 
3) In the last part, we create distance maps with which we can later differentiate between periventricular and deep WMH.

### Main preprocessing steps
- T1 brain extraction
```
fslmaths $T1 -mul $T1_MASK $T1_BRAIN
```
- T1 registration in FLAIR
```
antsRegistration \
--output [ $T1_TO_FLAIR_WARP_pre, $T1_IN_FLAIR ] \
--collapse-output-transforms 0 \
--dimensionality 3 \
--initial-moving-transform [ $FLAIR, $T1, 1 ] \
--initialize-transforms-per-stage 0 \
--interpolation Linear \
--transform Rigid[ 0.1 ] \
--metric MI[ $FLAIR, $T1, 1, 32, Regular, 0.25 ] \
--convergence [ 10000x111110x11110x100, 1e-08, 10 ] \
--smoothing-sigmas 3.0x2.0x1.0x0.0vox \
--shrink-factors 8x4x2x1 \
--use-estimate-learning-rate-once 1 \
--use-histogram-matching 1 \
--winsorize-image-intensities [ 0.005, 0.995 ] \
--write-composite-transform 1
```
- register T1 mask to FLAIR
```
antsApplyTransforms -d 3 -i $T1_MASK -r $FLAIR -t $T1_TO_FLAIR_WARP -o $T1_MASK_IN_FLAIR
fslmaths $T1_MASK_IN_FLAIR -thr 0.95 -bin $T1_MASK_IN_FLAIR
```
- FLAIR bias-correction
```
N4BiasFieldCorrection -d 3 -i $FLAIR -x $T1_MASK_IN_FLAIR -o $FLAIR_BIASCORR --verbose 1
```
- FLAIR brain-extraction
```
fslmaths $FLAIR -mul $T1_MASK_IN_FLAIR $FLAIR_BRAIN
fslmaths $FLAIR_BIASCORR -mul $T1_MASK_IN_FLAIR $FLAIR_BRAIN_BIASCORR
```
- register FLAIR to T1
```
antsApplyTransforms -d 3 -i $FLAIR_BRAIN_BIASCORR -r $T1_BRAIN -t $FLAIR_TO_T1_WARP -o $FLAIR_BRAIN_BIASCORR_IN_T1
antsApplyTransforms -d 3 -i $FLAIR_BIASCORR -r $T1 -t $FLAIR_TO_T1_WARP -o $FLAIR_BIASCORR_IN_T1
antsApplyTransforms -d 3 -i $FLAIR_BRAIN -r $T1_BRAIN -t $FLAIR_TO_T1_WARP -o $FLAIR_BRAIN_IN_T1
```
- register FLAIR to MNI
```
antsApplyTransforms -d 3 -i $FLAIR_BRAIN_BIASCORR -r $MNI_TEMPLATE -o $FLAIR_BRAIN_BIASCORR_IN_MNI -t $FLAIR_TO_T1_WARP -t $T1_TO_MNI_WARP
antsApplyTransforms -d 3 -i $FLAIR_BIASCORR -r $MNI_TEMPLATE_SKULL -o $FLAIR_BIASCORR_IN_MNI -t $FLAIR_TO_T1_WARP -t $T1_TO_MNI_WARP
antsApplyTransforms -d 3 -i $FLAIR_BRAIN -r $MNI_TEMPLATE -o $FLAIR_BRAIN_IN_MNI -t $FLAIR_TO_T1_WARP -t $T1_TO_MNI_WARP
```
- convert T1 and FLAIR from nii.gz to nii (we need this for LGA and LPA algorithms)
```
mri_convert $T1_IN_FLAIR $T1_IN_FLAIR_nii
mri_convert $FLAIR $FLAIR_nii
mri_convert $FLAIR_BIASCORR $FLAIR_BIASCORR_nii
```

### Creation of white matter mask - a big, ugly monster

### Creation of distance maps
# Output