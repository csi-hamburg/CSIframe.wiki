This pipeline provides a global and per-hemisphere output of peak width of skeletonized mean diffusivity (PSMD) based on the original [developer's  implementation](https://github.com/miac-research/psmd), as well as an adaptation in terms of the non-linear registration step. 

## Pipeline description
* Convert bvals and bvecs from .b (mrtrix format) to .bval and .bvec (fsl format)
* DTI fit
* Tract-Based Spatial Statistics
* Histogram analysis and calculation of PSMD
* Creation of individual and group-level csv files containing global and per-hemisphere PSMD values

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing)
### Containers
* mrtrix3
* fsl

## Code

* [psmd_csi.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/psmd/psmd_miac.sh)
* [psmd_miac.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/psmd/psmd_csi.sh)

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
| **psmd_csi/*/dwi/** or **psmd_miac/*/dwi/** |  |
| *_psmd.csv | Individual csv files with PSMD values |
| tbss | Directory containing TBSS output (can be used for QA) |
| - | - |
| **psmd_csi/derivatives/*/dwi/** or **psmd_miac/derivatives/*/dwi/**
| group_*_psmd.csv | csv file for each session separately, containing all subjects |

## Addressing dataset idiosyncrasies
Depending on your study population the MIAC workflow, using FNIRT for non-linear registration to MNI space, may provide insufficient registration quality. In our observation, using the ANTs SyN algorithm worked much better (psmd_csi.sh).