# Pipeline description
This pipeline contains the postprocessing of the PVS segmentation. The postprocessing is the same for the segmentation with the frangi filter and with the RORPO filter. The script can be summarized into three steps:
1. *thresholding of segmented masks:* all segmented masks are binary, but not coded with 0 and 1 but two random numbers. This script changes this to "true" binary masks.
2. *create one final PVS mask:* in the second step, we add up all masks and exclude WMH segmentations, to avoid double segmentation of voxels.
3. *registration to MNI:* registration of PVS mask to MNI space.
4. *extraction of quantification metrics:* we extract pvs count and volume for each subject. The script *_summary.sh (see [link](https://github.com/csi-hamburg/CSIframe/wiki/PVS-Segmentation:-Summary) will further summarize the individual data into one file.

## Pipeline specific dependencies
### Pipelines which need to be run first
* [Functional-MRI-processing](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
* [WMH Segmentation](https://github.com/csi-hamburg/CSIframe/wiki/WMH-Segmentation-2)

### Containers
* fsl
* mrtrix

## Code

- https://github.com/csi-hamburg/CSIframe/tree/main/pipelines/pvs_frangi/pvs_frangi_postproc.sh
- https://github.com/csi-hamburg/CSIframe/tree/main/pipelines/pvs_rorpo/pvs_rorpo_postproc.sh


## Inputs
| Folder | Name | Content |
| - |  - | - |
| **pvs_frangi/*/Segmentation/PVS** | | |
| | *_LeftBG_NAWM.nii.gz | Segmented PVS in left basal ganglia |
| | *_LeftCSO_NAWM.nii.gz | Segmented PVS in left centrum semiovale |
| | *_Midbrain_NAWM.nii.gz | Segmented PVS in midbrain |
| | *_RightBG_NAWM.nii.gz | Segmented PVS in right basal ganglia |
| | *_RightCSO_NAWM.nii.gz | Segmented PVS in right centrum semiovale |
| **fmriprep/*/anat/** | | |
| | *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| **$ENV_DIR/standard/** | | |
| | tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz | MNI T1 brain-extracted template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| **wmh/*/anat/LOCATE/** | | |
| | *_space-FLAIR_desc-masked_desc-wmh_desc-[ALGORITHM]_mask.nii.gz | WMH mask filtered, thresholded and binarized |


## Outputs
| Folder | Name | Content |
| - | - | - |
| **wmh/*/anat/** | | |
| | *_desc-preproc_desc-brain_T1w.nii/.nii.gz | Brain-extracted T1w (both in *nii.gz and *.nii format) |
| | *_space-FLAIR_desc-preproc_T1w.nii.gz | Preprocessed T1w rigidly registered to FLAIR space |
| | *_from-T1_to-FLAIR_Composite.h5 | Warp (rigid registration) from T1w to FLAIR space |
| | *_desc-brain_mask.nii.gz | Brain mask, available in FLAIR and MNI space. (Native space is T1, output from [Functional-MRI-processing](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing) |
| | *_from-T1_to-FLAIR_InverseComposite.h5 | Warp (rigid registration) from FLAIR to T1w space | 
| | *_FLAIR.nii | FLAIR in *.nii format |
| | *_desc-brain_FLAIR.nii.gz | Brain-extracted FLAIR. Available in native FLAIR space, in T1 and MNI space. Note: different from *_desc-biascorr_desc-brain_FLAIR.nii.gz . |
| | *_desc-biascorr_FLAIR.nii.gz | Bias-corrected FLAIR. Available in native FLAIR space, in T1 and MNI space. | 
| | *_desc-biascorr_desc-brain_FLAIR.nii.gz | Bias-corrected brain-extracted FLAIR. Available in native FLAIR space, in T1 and MNI space. |
| | *_desc-wm_mask.nii.gz | a white matter mask, including all white matter (normal appearing and lesioned), segmented by Freesurfer recon-all. Available both in T1, FLAIR and MNI space. |
| | *_desc-ventricle_mask.nii.gz | Ventricle mask, as segmented by Freesurfer recon-all. Available in T1, FLAIR and MNI space. |
| | *_desc-brainwithoutribbon_mask.nii.gz | Final mask used for filtering of WMH, available in T1 and FLAIR space. This mask includes white matter, excludes the cortex plus surroundings (we experienced that a double-dilated ribbon mask has the optimal size, it will cut out all cortical voxels that were accidentially segmented as WMH (happens in nearly all algorithms but especially with BIANCA) without cutting out too much of the actual WMH), excludes the corpus callosum + basal ganglia + ventricles. ![image](https://user-images.githubusercontent.com/50658271/171842975-b9c6293d-bdf6-4ce7-811d-b79c24dfccf7.png) We aimed for the perfect balance between avoiding false positive segmentations (cerebral cortex) and missing WMH close to the cerbral cortex (i. e. false negatives). |
| | *_distancemap.nii.gz | Distancemap indicating the distance in voxel from the ventricles. Available in T1, FLAIR and MNI space. |
| | *_desc-wmperi_mask.nii.gz | Mask of the periventricular white matter. Available in T1, FLAIR and MNI space. This mask also includes the ventricles, since the ventricle mask is rather rough and eventually cuts out caps of the periventricular white matter - a region that is important to be included in the WMH segmentation. |
| | *_desc-wmdeep_mask.nii.gz | Mask of the deep white matter. Available in T1, FLAIR and MNI space. |

# Addressing dataset idiosyncrasies
