# Pipeline description
This pipeline contains the preprocessing of the anatomical images for the WMH segmentation. The script can be summarized into four steps:
1. *main processing steps:* among other, this includes brain extraction of T1 and FLAIR, registration of T1 on FLAIR and vice versa, registration of FLAIR on MNI, and FLAIR bias-correction.
2. *creation of white matter mask used for WMH filtering:*
3. *registrations:* registration of ventricle mask to FLAIR and MNI, registration of white matter mask to FLAIR and MNI, and registration of brain mask to MNI.
4. *calculation of distance map and extraction of periventricular and deep white matter masks*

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
| Folder | Name | Content |
| - |  - | - |
| **raw_bids/*/anat/** | | |
| | *_FLAIR.nii.gz | FLAIR |
| **fmriprep/*/anat/** | | |
| | *_desc-preproc_T1.nii.gz | Bias field corrected T1w |
| | *_desc-brain_mask.nii.gz | binary brain mask in T1 space |
| | *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| **$ENV_DIR/standard/** | | |
| | tpl-MNI152NLin2009cAsym_res-01_T1w.nii.gz | MNI T1 template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| | tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz | MNI T1 brain-extracted template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| **freesurfer/*/mri/** | | |
| | aseg.mgz | subcortical segmentation from freesurfer (generated within [fMRI prep](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing)) |
| | rawavg.mgz | freesurfer input |


## Outputs
Some outputs are temporary files which are only needed for other output but not saved longitudinally. These files are saved under /tmp/. If files of the temporary output are wished to be saved, change "/tmp/" to "$OUT_DIR/". 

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
| | *_desc-biascorr_desc-brain_FLAIR.nii.gz | Bias-corrected brain-extracted FLAIR |
| | *_space-T1_desc-brain_FLAIR.nii.gz | Brain-extracted FLAIR in T1 space |
| | *_space-T1_desc-biascorr_desc-brain_FLAIR.nii.gz | Bias-corrected brain-extracted FLAIR in T1 space |
| | *_space-MNI_desc-biascorr_FLAIR.nii.gz | Bias-corrected FLAIR in MNI space |
| | *_space-MNI_desc-brain_FLAIR.nii.gz | Brain-extracted FLAIR in MNI space |
| | *_space-MNI_desc-biascorr_desc-brain_FLAIR.nii.gz | Bias-corrected brain-extracted FLAIR in MNI space |
| | *_desc-wm_mask.nii.gz | a white matter mask, including all white matter (normal appearing and lesioned), segmented by Freesurfer recon-all. Available both in T1, FLAIR and MNI space. |
| | *_desc-ventricle_mask.nii.gz | Ventricle mask, as segmented by Freesurfer recon-all. Available in T1, FLAIR and MNI space. |
| | *_space-T1_desc-brainwithoutribbon_mask.nii.gz | Final mask used for filtering of WMH, in T1 space. This mask includes white matter, excludes the ribbon plus surrounding (we experienced that a double-dilated ribbon mask has the optimal size, it will cut out all cortical voxels that were accidentially segmented as WMH (happens in nearly all algorithms but especially with BIANCA) without cutting out too much of the actual WMH), excludes the corpus callosum + basal ganglia, and an eroded part of the ventricles (we want to keep the outer part of the ventricles, otherwise periventricular WMH is wrongly cut out, but we want to exclude the inner part of ventricles in which false positive WMH may be segmented due to calcification). |
| | *_space-FLAIR_desc-brainwithoutribbon_mask.nii.gz | Final mask used for filtering of WMH, in FLAIR space. See above for description which regions are included. |
| | *_space-MNI_desc-brain_mask.nii.gz | Brain mask registered to MNI space. |
| | *_distancemap.nii.gz | Distancemap indicating the distance in voxel from the ventricles. Available in T1, FLAIR and MNI space. |
| | *_desc-wmperi_mask.nii.gz | Mask of the periventricular white matter. Available in T1, FLAIR and MNI space. This mask also includes the ventricles, since the ventricle mask is rather rough and eventually cuts out caps of the periventricular white matter - a region that is important to be included in the WMH segmentation. |
| | *_desc-wmdeep_mask.nii.gz | Mask of the deep white matter. Available in T1, FLAIR and MNI space. |

![image](https://user-images.githubusercontent.com/50658271/171842975-b9c6293d-bdf6-4ce7-811d-b79c24dfccf7.png)
-> one example image. You can see, that the outer side of the ventricles are also covered to not miss periventricular lesions. Moreover, subcortical grey matter regions are cut out. The cortex is excluded plus an area surrounding the cortex. We tried to find the perfect balance between excluding false positive segmentations from the cortex and missing false negative lesions close to the cortex. Since lesions close to the cortex were rare, a good solution was to dilate the cortical mask 2 to fully avoid false positive segmentations of the cortex. The corpus callosum is cut out as well (as visible in slice 5).
