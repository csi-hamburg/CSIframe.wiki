Preprocessing of MR diffusion imaging data leverages QSIprep - a preconfigured pipelining uniting most recent developments diffusion processing.

## Pipeline description
### Anatomical preprocessing
* N4 bias field correction
* Skull stripping
* Spatial normalization to MNI
* Tissue segmentation of CSF, WM and GM
### Diffusion preprocessing
* MP-PCA denoising 
* Gibbs unringing 
* N4 bias correction
* Intensity scaling
* Head-motion and eddy current correction 
* Susceptibility distortion correction

Pipeline specific dependencies
Pipelines which need to be run first

    DICOM import with dataset_helper.sh
    definition of heuristic file
    definition of metadataextra file (for ASL only)

Containers / code

    heudiconv
    pydeface
    csi-miniconda (python)
    fsl
    edit_aslbids.py
    handle_scanstsvfile.py


## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/qsiprep/qsiprep.sh

## Inputs
| Name | Content |
| - | - |
| **raw_bids/*/dwi/** | |
| *_dwi.nii.gz | DWI |
| *_dwi.json  | DWI JSON sidecar |
| *_dwi.bvec  | bvecs |
| *_dwi.bval  | bvals |
| - | - |
| **raw_bids/*/anat** | |
| *_T1w.nii.gz | T1w |
| *_T1w.json | T1w JSON sidecar |


## Outputs
Based on the [qsiprep documentation](https://qsiprep.readthedocs.io/en/latest/preprocessing.html#preprocessed-data-qsiprep-derivatives).

| Name | Content |
| - | - |
| **qsiprep/anat/** | Default volumetric output spaces include ACPC-aligned and MNI152NLin2009cAsym |
| *_desc-brain_mask.nii.gz | Brain mask derived using ANTs’ antsBrainExtraction.sh |
| *_desc-preproc_T1w.nii.gz | Bias field corrected T1w file, using ANTS’ N4BiasFieldCorrection |
| *_dseg.nii.gz | Tissue class map derived using FAST in MNI |
| *_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5 | Composite (warp and affine) transform to map from MNI to T1 space |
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
