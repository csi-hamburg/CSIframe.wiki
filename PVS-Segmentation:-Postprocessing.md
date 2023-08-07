# Pipeline description
This pipeline contains the postprocessing of the PVS segmentation. The postprocessing is the same for the segmentation with the frangi filter and with the RORPO filter. The script can be summarized into three steps:
1. *thresholding of segmented masks:* all segmented masks are binary, but not coded with 0 and 1 but two random numbers. This script changes this to "true" binary masks.
2. *create one final PVS mask:* in the second step, we add up all masks and exclude WMH segmentations, to avoid double segmentation of voxels. This steps also includes the filtering of a manually drawn mask to exclude the posterior horns of the ventricles (picture 1) and the aqueduct (picture 2). The manually drawn mask is named "manual_mask_aqueduct-posterior_ventricles.nii.gz" and can be found in the subfolder */data/pvs_frangi/sourcedata. The mask was drawn in MNI space and then registered onto the individual space with the inverse warp. The result is quite nice. Both the false positive segmentations in the aqueduct (example picture 3 - in red the segmentation, in white the mask) and in the posterior ventricles (example picture 4 - in red the segmentation, in white the mask) are cut out.

![image](https://github.com/csi-hamburg/CSIframe/assets/50658271/f4a94640-9fa8-48b2-9a2f-4c6a5193eddd)
![image](https://github.com/csi-hamburg/CSIframe/assets/50658271/3c4fdd28-1504-4563-9177-9ea29b0ef1bc)
![image](https://github.com/csi-hamburg/CSIframe/assets/50658271/4211ab83-cc2a-4905-b0e9-33fab1a7b984)
![image](https://github.com/csi-hamburg/CSIframe/assets/50658271/d027381f-d3c0-4765-b7d5-0a436aedc536)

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
| | *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w to MNI space |
| | *_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5 | Composite (warp and affine) transform to transform MNI to T1 space |
| | *_desc-preproc_T1.nii.gz | Bias field corrected T1w |
| **$ENV_DIR/standard/** | | |
| | tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz | MNI T1 brain-extracted template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| **wmh/*/anat/LOCATE/** | | |
| | *_space-FLAIR_desc-masked_desc-wmh_desc-[ALGORITHM]_mask.nii.gz | WMH mask filtered, thresholded and binarized |
| **pvs_frangi/sourcedata/** | | |
| | manual_mask_aqueduct_posterior_ventricles.nii.gz | Manually segmented mask in MNI space of (false positive) PVS in posterior ventricles and aqueduct (see Pipeline Description above for details). Mask is needed to cut out false positive segmentations |

## Outputs
| Folder | Name | Content |
| - | - | - |
| **pvs_frangi/*/Segmentation/PVS** | | |
| | *_LeftBG_NAWM_thresh.nii.gz | Segmented PVS in left basal ganglia, binarized with 0 and 1 |
| | *_LeftCSO_NAWM_thresh.nii.gz | Segmented PVS in left centrum semiovale, binarized with 0 and 1 |
| | *_Midbrain_NAWM_thresh.nii.gz | Segmented PVS in midbrain, binarized with 0 and 1 |
| | *_RightBG_NAWM_thresh.nii.gz | Segmented PVS in right basal ganglia, binarized with 0 and 1 |
| | *_RightCSO_NAWM_thresh.nii.gz | Segmented PVS in right centrum semiovale, binarized with 0 and 1 |
| | *_space-T1_desc-pvs_mask.nii.gz | Binary mask containing segmentation of all regions. WMH segmentations were already substracted. |
| | *_space-MNI_desc-pvs_mask.nii.gz | Binary mask containing segmentation of all regions, registered into MNI space. |
| | *_space-T1_manual_mask_aqueduct_posterior_ventricles.nii.gz | Binary mask for subtraction of false positive segmentations in posterior ventricles and aqueduct |
| **pvs_frangi/derivatives** | | |
| | *_pvsvolume.csv | PVS volume |
| | *_pvscount.csv | PVS count |

# Addressing dataset idiosyncrasies

