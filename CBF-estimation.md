Arterial spin labeling (ASL) perfusion MRI pipeline which performs preprocessing of ASL data and cerebral blood flow (CBF) computations (ASLprep, https://aslprep.readthedocs.io/en/latest/). For details including references check out the developers' readthedocs.

## Pipeline description
* CBF computation in native space
   * General kinetic model
   * SCORE 
   * SCRUB
   * BASIL
* Computation of quality control measures
* Registration to different output spaces
   * T1w space
   * Standard space (MNI152NLin2009cAsym)
* Regional quantification of voxel-wise maps according to Schaefer and HarvardOxford parcellations

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* ASL preprocessing (same aslprep call)
### Containers / code
* aslprep

## Code

https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/aslprep/aslprep.sh

## Inputs
Based on the [ASLprep documentation](https://aslprep.readthedocs.io/en/latest/outputs.html).

### Anatomical
| Name | Content |
| - | - |
| **aslprep/*/anat/** | Default standard space is MNI152NLin2009cAsym |
| *_desc-brain_mask.nii.gz | Brain mask derived using ANTs’ antsBrainExtraction.sh |
| *_desc-preproc_T1w.nii.gz | Bias field corrected T1w file, using ANTS’ N4BiasFieldCorrection |
| *_dseg.nii.gz | Tissue class map derived using FSL FAST |
| *_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5 | Composite (warp and affine) transform to map from MNI to T1 space |
| *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| *_label-CSF_probtissue.nii.gz | Tissue probability map CSF |
| *_label-GM_probtissue.nii.gz | Tissue probability map GM |
| *_label-WM_probtissue.nii.gz | Tissue probability map WM |

### ASL
| Name | Content |
| - | - |
| **qsiprep/*/perf/** | Volumetric output spaces include asl, T1w and MNI152NLin2009cAsym |
| *_confounds_regressors.tsv | A tab-separated value file with one column per calculated confound and one row per timepoint/volume |
| *_quality_control_cbf.csv | Summary QC measures |
| *_aslref.nii.gz | ASL reference image |
| *_desc-brain_mask.nii.gz | Brain mask of ASL reference image |
| *_desc-preproc_asl.nii.gz | Preprocessed ASL time series |

## Outputs
Based on the [ASLprep documentation](https://aslprep.readthedocs.io/en/latest/outputs.html).

| Name | Content |
| - | - |
| **qsiprep/*/perf/** | Volumetric output spaces include asl, T1w and MNI152NLin2009cAsym |
| *_quality_control_cbf.csv | Summary QC measures |
| *_cbf.nii.gz | Computed CBF time series |
| *_mean_cbf.nii.gz | Mean CBF across time |
| *_desc-score_cbf.nii.gz | CBF timeseries denoised with SCORE |
| *_desc-score_mean_cbf.nii.gz | Mean CBF denoised with SCORE |
| *_desc-scrub_cbf.nii.gz | Mean CBF denoised with SCRUB |
| *_desc-basil_cbf.nii.gz | Mean CBF computed with BASIL |
| *_desc-bat_cbf.nii.gz | Bolus arrival time (in seconds) [BASIL] |
| *_desc-pvc_cbf.nii.gz | Partial volume corrected CBF (BASIL) |
| - | - |
| *\_desc_schaefer200x17_\* | Mean CBF by Schaefer200x17 parcellation |
| *\_desc_schaefer200x7_\* | Mean CBF by Schaefer200x7 parcellation |
| *\_desc_schaefer400x17_\* | Mean CBF by Schaefer400x17 parcellation |
| *\_desc_schaefer400x7_\* | Mean CBF by Schaefer400x7 parcellation |
| *\_desc_schaefer200x17_\* | Mean CBF by Schaefer200x17 parcellation |
| *\_desc_HarvardOXford_\* | Mean CBF by HarvardOxford parcellation |


## Addressing dataset idiosyncrasies

### Method for CBF computation
Various methods for CBF computation are available and may be specified in the aslprep call.
