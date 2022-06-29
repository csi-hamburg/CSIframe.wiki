Arterial spin labeling (ASL) perfusion MRI pipeline which performs preprocessing of ASL data and cerebral blood flow (CBF) computations (ASLprep, https://aslprep.readthedocs.io/en/latest/). For details including references check out the developers' readthedocs.

## Pipeline description
### Structural preprocessing of T1w
* Bias field correction
* Brain extraction
* Brain tissue segmentation
* Spatial normalization
### ASL preprocessing
* Reference image estimation of ASL time series
* Calculation of brain mask based on ASL reference
* Head-motion correction
* Confounds estimation for quality assessment
* Susceptibility distortion correction

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
### Containers / code
* aslprep

## Code

https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/aslprep/aslprep.sh

## Inputs
| Name | Content |
| - | - |
| **raw_bids/*/perf/** | |
| *_asl.nii.gz | ASL time series (label/control images) |
| *_asl.json  | ASL JSON sidecar |
| *_m0scan.nii.gz  | M0 scan |
| *_m0scan.json  | M0 scan JSON sidecar |
| - | - |
| **raw_bids/*/anat** | |
| *_T1w.nii.gz | T1w |
| *_T1w.json | T1w JSON sidecar |

## Outputs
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

## Addressing dataset idiosyncrasies
Depending on your ASL acquisition you will need to adapt the aslprep call. 
### Slice time correction
In case of 2D acquisitions slice time correction may be necessary. Here, we used a 3D acquisition and therefore disabled slice time correction.
### SDC workflow
Here, we used fMRIPrep's field-map less approach.

