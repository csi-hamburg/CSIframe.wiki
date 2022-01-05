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

# Preprocessing - wmh_01_prep
## Applied commands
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
```

### Creation of white matter mask - a big, ugly monster
The single steps of these commands are:
- registration from fsaverage space to single-subject space with mri_label2vol and conversion from .mgz file type to nifti
- creation of white matter mask
- extraction of WMH segmented by freesurfer
- creation of ventricle mask
- combining the white matter mask, the WMH mask and the ventricle mask into one file
- creation of ribbon mask (the cortex). After creation, we dilate the ribbon twice. We experienced that this mask has the optimal size, it will cut out all cortical voxels that were accidentially segmented as WMH without cutting out WMH.
- creation and dilation of a corpus callosum mask. We need this because some algorithms tend to segment alongside the corpus callosum 
- now, this all goes together by subtracting the regions we do not want to be segmented (ribbon mask and corpus callosum mask) from the T1 mask. Then, we multiply this with the region we are actually interested in (the white matter, the ventricles and the WMH)
- last step is the registration of this final mask into the FLAIR-space et voilà, we have a filter mask! 


We will not save all the output that is created, because 90% of the files are just temporary files that we do not need again. The only files that we save are the white matter masks, the ventricle masks and the finalized mask for the filtering. The rest will not be saved. If you need additional output, change the path of the output file from /tmp/.. to $OUT_DIR/...
```
mri_label2vol --seg $ASEG_freesurfer --temp $TEMPLATE_native --o $ASEG_native --regheader $ASEG_freesurfer
mri_convert $ASEG_native $ASEG_nii
fslmaths $ASEG_nii -thr 41 -uthr 41 -bin $WM_right
fslmaths $ASEG_nii -thr 2 -uthr 2 -bin $WM_left
fslmaths $WM_right -add $WM_left -bin $WMMASK_T1
fslmaths $ASEG_nii -thr 77 -uthr 77 -bin $FREESURFER_WMH
fslmaths $ASEG_nii -thr 43 -uthr 43 -bin $VENTRICLE_right
fslmaths $ASEG_nii -thr 4 -uthr 4 -bin $VENTRICLE_left
fslmaths $VENTRICLE_right -add $VENTRICLE_left -bin $VENTRICLEMASK_T1
fslmaths $VENTRICLEMASK_T1 -add $WMMASK_T1 -add $FREESURFER_WMH -bin $VENTRICLEWMWMHMASK
fslmaths $ASEG_nii -thr 42 -uthr 42 -bin $RIBBON_right
fslmaths $ASEG_nii -thr 3 -uthr 3 -bin $RIBBON_left
fslmaths $RIBBON_right -add $RIBBON_left -bin $RIBBONMASK
fslmaths $RIBBONMASK -bin -dilM $RIBBONMASK
fslmaths $RIBBONMASK -bin -dilM $RIBBONMASK
fslmaths $ASEG_nii -thr 251 -bin $CCMASK
fslmaths $CCMASK -bin -dilM $CCMASK
fslmaths $T1_MASK -sub $RIBBONMASK -sub $CCMASK $BRAINWITHOUTRIBBON_MASK
fslmaths $BRAINWITHOUTRIBBON_MASK -mul $VENTRICLEWMWMHMASK $BRAINWITHOUTRIBBON_MASK
antsApplyTransforms -i $BRAINWITHOUTRIBBON_MASK -r $FLAIR -t $T1_TO_FLAIR_WARP -o $BRAINWITHOUTRIBBON_MASK_FLAIR
fslmaths $BRAINWITHOUTRIBBON_MASK_FLAIR -bin $BRAINWITHOUTRIBBON_MASK_FLAIR
```


### Creation of distance maps
- register the ventriclemask to FLAIR
```
antsApplyTransforms -i $VENTRICLEMASK_T1 -r $FLAIR -t $T1_TO_FLAIR_WARP -o $VENTRICLEMASK_FLAIR
fslmaths $VENTRICLEMASK_FLAIR -bin $VENTRICLEMASK_FLAIR
```
- create the distancemap (this step takes some time, approx. 1 hour per subject)
```
distancemap -i $VENTRICLEMASK_FLAIR -m $T1_MASK_IN_FLAIR -o $DISTANCEMAP
```
- create periventricular and deep white matter masks for filtering. we add the ventricles to the periventricular masks to smoothen the borders and to assure that no periventricular lesions are cut out from the mask.
```
fslmaths $DISTANCEMAP -uthr 10 -bin $WMMASK_peri
fslmaths $WMMASK_peri -add $VENTRICLEMASK_FLAIR -bin $WMMASK_peri
fslmaths $DISTANCEMAP -thr 10 -bin $WMMASK_deep
```

## Output
This first script is already quite big. What output do we get from it?
- processed T1 images: brain-extracted T1, T1 registered to FLAIR (nii.gz + nii)
- processed FLAIR images: bias-corrected FLAIR, brain-extracted FLAIR, bias-corrected + brain-extracted FLAIR. All these images are registered to three spaces: FLAIR, T1 + MNI. Moreover, the "original" FLAIR (unregistered, not bias-corrected, not brain-extracted) is converted to nii 
- warp fields: warp field from T1 to FLAIR, warp field from FLAIR to T1 (dont be confused, it is not called FLAIR to T1 but T1_to_FLAIR_Inverse)
- distancemap (in FLAIR space)
- masks: brain mask in FLAIR, white matter mask in T1, ventricle mask in T1 + FLAIR, filtering mask in T1 + FLAIR, periventricular white matter mask + deep white matter mask in FLAIR

# Segmentation - wmh_02_segment
# Combination - wmh_03_combine
# Post-processing - wmh_04_postproc
# Find the right threshold