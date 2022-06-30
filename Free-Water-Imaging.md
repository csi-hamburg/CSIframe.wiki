Free-water elimination in diffusion MRI and estimation of scalar diffusion tensor imaging measures based on free-water corrected and negative eigenvalue corrected tensors. The free-water imaging algorithm was developed by Ofer Pasternak and Fan Zhang.

## Pipeline description
* Convert bvals and bvecs from .b (mrtrix format) to .bval and .bvec (fsl format)
* Free-water elimination and tensor reconstruction
* Estimation of free-water corrected and negative eigenvalue corrected diffusion measures
* Register free-water output to MNI space (FSL_HCP1065_FA_1mm.nii.gz)

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing)
### Containers
* Free-Water-master
* mrtrix3
* fsl

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/freewater/freewater.sh

## Inputs

| Name | Content |
| - | - |
| **qsiprep/*/dwi/** | |
| *_space-T1w_desc-preproc_dwi.nii.gz | Preprocessed DWI in T1w space |
| *_space-T1w_desc-brain_mask.nii.gz  | Brain mask of preprocessed DWI|
| *_space-T1w_desc-preproc_dwi.b  | File containing bvals and bvecs (mrtrix3 format)|

## Outputs

| Name | Content |
| - | - |
| **freewater/*/dwi/** | Default output spaces include T1w and MNI (FSL_HCP1065_FA_1mm) |
| *_FW.nii.gz | Free-water map |
| *_desc-FWCorrected_tensor.nii.gz | The tensor map after correcting for free-water |
| *_NegativeEigMap.nii.gz | Map (mask) of voxels with negative DTI eigenvalues |
| *_desc-DTINoNeg_tensor.nii.gz | The tensor map after correcting for negative DTI eigenvalues but before correcting for free-water |
| *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| *_label-CSF_probtissue.nii.gz | Tissue probability map CSF |
| *_label-GM_probtissue.nii.gz | Tissue probability map GM |
| *_label-WM_probtissue.nii.gz | Tissue probability map WM |
| - | - |
| **qsiprep/*/dwi/** | Default volumetric output spaces include ACPC-aligned and MNI152NLin2009cAsym |
| *_confounds.tsv | A tab-separated value file with one column per calculated confound and one row per timepoint/volume |
| *_desc-ImageQC_dwi.csv | Summary QC measures |
| *_desc-SliceQC_dwi.json | Slice QC |
| *_desc-ImageQC_dwi.csv | additional QC including eddy params |
| *_desc-brain_mask.nii.gz | The generous brain mask that should be reduced probably |
| *_desc-preproc_dwi.nii.gz | Resampled DWI series including all b0 images. |
| *_desc-preproc_dwi.bval, *desc-preproc_dwi.bvec | FSL-style bvals and bvecs files. These will be incorrectly interpreted by MRTrix, but will work with DSI Studio and Dipy. Use the .b file for MRTrix |
| *_desc-preproc_dwi.b | The gradient table to import data into MRTrix. This and the _dwi.nii.gz can be converted directly to a .mif file using the mrconvert -grad _dwi.b command |
| *_bvecs.nii.gz | Each voxel contains a gradient table that has been adjusted for local rotations introduced by spatial warping |
| *_cnr.nii.gz | Each voxel contains a contrast-to-noise model defined as the variance of the signal model divided by the variance of the error of the signal model |
| *_dwiref.nii.gz | The b0 template |

## Addressing dataset idiosyncrasies
We recommend to fit the pipeline to the individual dataset in terms of susceptibility distortion correction (SDC). 
### AP/PA acquired data
If DWI was acquired "blip-up/blip-down" (= ap/pa) Phase Encoding POLARity techniques (PEPOLAR, TOPUP) is the SDC method of choice. QSIprep recognizes existence of "blip-up/blip-down" acquired B0 zeroes and defaults to PEPOLAR without specificying it during the command call. 
### Non-AP/PA acquired data
In case B0s were acquired homogenously SyN SDC is used by providing the flags `--use-syn-sdc` and `--force-syn`
