# Pipeline description
This pipeline contains the preprocessing of the anatomical images for the WMH segmentation.

## Pipeline specific dependencies
### Pipelines which need to be run first
* [Functional-MRI-processing](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing)
### Containers
* fsl
* freesurfer
* mrtrix
* antsrnet

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/wmh/wmh_01_prep.sh

## Inputs
| Name | Content |
| - | - |
| **raw_bids/*/anat/** | |
| *_FLAIR.nii.gz | FLAIR |
| - | - |
| **fmriprep/*/anat/** | |
| *_desc-preproc_T1.nii.gz | Bias field corrected T1w |
| *_desc-brain_mask.nii.gz | binary brain mask in T1 space |
| *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| - | - |
| **$ENV_DIR/standard/** | |
| tpl-MNI152NLin2009cAsym_res-01_T1w.nii.gz | MNI T1 template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz | MNI T1 brain-extracted template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| - | - |
| **freesurfer/*/mri/** | |
| aseg.mgz | subcortical segmentation from freesurfer (generated within [fMRI prep](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing)) |
| rawavg.mgz | freesurfer input |


## Outputs
| Folder | Name | Content |
| - | - | - |
| **wmh/*/anat/** | | |
| | *_desc-preproc_desc-brain_T1w.nii/.nii.gz | Brain-extracted T1w (both in *nii.gz and *.nii format) |
| | *_space-FLAIR_desc-preproc_T1w.nii.gz | Preprocessed T1w rigidly registered to FLAIR space |
| | *_from-T1_to-FLAIR_Composite.h5 | Warp (rigid registration) from T1w to FLAIR space |
| | *_space-FLAIR_desc-brain_mask.nii.gz | Brain mask in FLAIR space |
| | *_from-T1_to-FLAIR_InverseComposite.h5 | Warp (rigid registration) from FLAIR to T1w space | 
| | *_FLAIR.nii | FLAIR in *.nii format |
| | *_desc-brain_FLAIR.nii.gz | Brain-extracted FLAIR |
| | *_desc-biascorr_FLAIR.nii.gz | Bias-corrected FLAIR | 
| | *_space-T1_desc-biascorr_FLAIR.nii.gz | Bias-corrected FLAIR in T1 space |
| | *_desc-biascorr_desc-brain_FLAIR.nii.gz | 


# Applied commands
Anatomy of this script:
1) The first part contains the main preprocessing steps
2) Part 2 creates an ultimate white matter mask, with which we can later filter all lesions. This part is a big, ugly monster, but it is not possible to make it more aesthetic.
3) In the last part, we create distance maps with which we can later differentiate between periventricular and deep WMH.

## 1. Main preprocessing steps
- T1 brain extraction (CMD_T1_EXTRACT_BRAIN)
- T1 registration in FLAIR (CMD_T1_TO_FLAIR)
- register T1 mask to FLAIR (CMD_T1_MASK_TO_FLAIR and CMD_THRESHOLD_MASK)
- FLAIR bias-correction (CMD_BIASCORR_FLAIR)
- FLAIR brain-extraction (CMD_FLAIR_BRAIN_EXTRACT and CMD_FLAIR_BRAIN_BIASCORR_EXTRACT)
- register FLAIR to T1 (CMD_FLAIR_BRAIN_BIASCORR_IN_T1, CMD_FLAIR_BIASCORR_IN_T1 and CMD_FLAIR_BRAIN_IN_T1)
- register FLAIR to MNI (CMD_FLAIR_BRAIN_BIASCORR_IN_MNI, CMD_FLAIR_BIASCORR_IN_MNI and CMD_FLAIR_BRAIN_IN_MNI)
- convert T1 and FLAIR from nii.gz to nii (we need this for LGA and LPA algorithms; CMD_convert_T1 and CMD_convert_FLAIR)

## 2. Creation of white matter mask
We will not save all the output that is created, because 90% of the files are just temporary files that we do not need again. The only files that we save are the white matter masks, the ventricle masks and the finalized mask for the filtering. The rest will not be saved. If you need additional output, change the path of the output file in the script from "/tmp/.." to "$OUT_DIR/.."


The single steps of these commands are:
- registration from fsaverage space to single-subject space with mri_label2vol and conversion from .mgz file type to nifti (CMD_prepare_wmmask and CMD_convert_wmmask)
- creation of white matter mask (CMD_create_wmmask_right, CMD_create_wmmask_left and CMD_merge_wmmasks)
- extraction of WMH segmented by freesurfer (CMD_create_freesurferwmh_mask)
- creation of ventricle mask (CMD_create_ventriclemask_right, CMD_create_ventriclemask_left and CMD_merge_ventriclemasks)
- combining the white matter mask, the WMH mask and the ventricle mask into one file (CMD_create_ventriclewmmask)
- creation of ribbon mask (the cortex). After creation, we dilate the ribbon twice. We experienced that this mask has the optimal size, it will cut out all cortical voxels that were accidentially segmented as WMH (happens in nearly all algorithms but especially with BIANCA) without cutting out too much of the actual WMH (CMD_create_ribbonmask_right, CMD_create_ribbonmask_left, CMD_merge_ribbonmasks, CMD_threshold_ribbonmask and CMD_threshold_ribbonmaskagain)
- creation and dilation of a corpus callosum mask. We need this because some algorithms tend to segment alongside the corpus callosum (CMD_create_cc and CMD_dilate_cc)
- create masks to cut out additional regions that are not of interest for WMH segmentation, such as caudatus, putamen and pallidum (all commands between CMD_create_caudate_left and CMD_dilate_pallidum_right)
- create mask with ventricle slightly smaller than the actual ventricle mask to exclude possible false positive segmentations inside ventricles (mostly happening due to calcification inside ventricles wrongly segmented as WMH). This mask has to be smaller than the actual ventricle mask because otherwise, periventricular WMHs are cut out (CMD_erode_ventriclemask)
- now, this all goes together by subtracting the regions we do not want to be segmented from the T1 mask and multiply this with the region we are actually interested in (CMD_new_brainmask and CMD_final_mask)
- last step is the registration of this final mask into the FLAIR-space et voilà, we have a filter mask! (CMD_final_mask_in_FLAIR and CMD_BINARIZE_FINAL_MASK_FLAIR)

![image](https://user-images.githubusercontent.com/50658271/171842975-b9c6293d-bdf6-4ce7-811d-b79c24dfccf7.png)
-> one example image. You can see, that the outer side of the ventricles are also covered to not miss periventricular lesions. Moreover, subcortical grey matter regions are cut out. The cortex is excluded plus an area surrounding the cortex. We tried to find the perfect balance between excluding false positive segmentations from the cortex and missing false negative lesions close to the cortex. Since lesions close to the cortex were rare, a good solution was to dilate the cortical mask 2 to fully avoid false positive segmentations of the cortex. The corpus callosum is cut out as well (as visible in slice 5).

## 3.1 Registrations
- registration of ventricle mask to FLAIR and MNI for distancemap (CMD_VENTRICLEMASK_TO_FLAIR, CMD_BINARIZE_VENTRICLEMASK_FLAIR, CMD_VENTRICLEMASK_TO_MNI and CMD_BINARIZE_VENTRICLEMASK_MNI)
- registration of white matter mask to FLAIR and MNI (CMD_WMMASK_TO_FLAIR, CMD_BINARIZE_WMMASK_FLAIR, CMD_WMMASK_TO_MNI and CMD_BINARIZE_WMMASK_MNI)
- register brain mask to MNI (CMD_BRAINMASK_TO_MNI and CMD_BINARIZE_BRAINMASK_MNI)

## 3.2 Creation of distance maps
In the next step, we will create distancemaps to retrieve masks for the periventricular and deep white matter space. The periventricular masks will be additionally added with the ventriclemask to smoothen the borders and to assure that no periventricular lesions are cut out from the mask. This will be done in the FLAIR, T1 and MNI space (CMD_create_distancemap*, CMD_upperthreshold_distancemap*, CMD_make_peri_beautiful*, CMD_threshold_distancemap*)


# Output
- processed T1 images: brain-extracted T1, T1 registered to FLAIR (nii.gz + nii)
- processed FLAIR images: bias-corrected FLAIR, brain-extracted FLAIR, bias-corrected + brain-extracted FLAIR. All these images are registered to three spaces: FLAIR, T1 + MNI. Moreover, the "original" FLAIR (unregistered, not bias-corrected, not brain-extracted) is converted to nii 
- warp fields: warp field from T1 to FLAIR, warp field from FLAIR to T1 (dont be confused, it is not called FLAIR to T1 but T1_to_FLAIR_Inverse)
- distancemap in FLAIR/T1/MNI
- masks: 
     - brain mask in FLAIR
     - white matter mask in T1/FLAIR/MNI
     - ventricle mask in T1/FLAIR/MNI
     - filtering mask in T1/FLAIR
     - periventricular white matter mask + deep white matter mask in T1/FLAIR/MNI