Preprocessing of resting state fMRI data leverages [fMRIprep](https://fmriprep.org/en/stable/index.html) which unites best practices of functional MRI processing in a preconfigured pipeline.

## Pipeline description
### Anatomical preprocessing
* N4 bias field correction
* Skull stripping
* Spatial normalization to MNI
* Tissue segmentation of CSF, WM and GM
* Surface preprocessing (FreeSurfer)
* Brain mask refinement
### BOLD preprocessing
* Reference image estimation (if "sbref" not available) 
* Skull strip BOLD
* Head-motion estimation (`mcflirt`, using reference)
* Slice time correction (AFNI's `3dTShift`)
* Susceptibility distortion correction
* EPI to T1w registration
* Spatial normalization to standard spaces
* EPI to FreeSurfer surfaces
* CIFTI-output creation (HCP's `fsLR`)
* Confounds estimation
* ICA-AROMA denoising

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
### Containers
* fmriprep

## Code
https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/fmriprep/fmriprep.sh

## Outputs
Taken from [fmriprep documentation](https://fmriprep.org/en/stable/outputs.html).

| Name | Content |
| - | - |
| **fmriprep/*/anat/** | Default output spaces include fsnative, fsaverage, fsaverage5, MNI152NLin6Asym, MNI152NLin2009cAsym, T1w, func |
| *_desc-aparcaseg_dseg.nii.gz | |
| *_desc-aseg_dseg.nii.gz | |
| *_desc_brain_mask.json | Brain mask JSON sidecar |
| *_desc_brain_mask.nii.gz | Brain mask derived using ANTs’ antsBrainExtraction.sh |
| *_desc-preproc_T1w.json | Bias field corrected T1w JSON sidecar |
| *_desc-preproc_T1w.nii.gz | Bias field corrected T1w, using ANTS’ N4BiasFieldCorrection |
| *_dseg.nii.gz | Tissue class map derived using FAST in MNI |
| *_from-fsnative_to-T1w_mode-image_xfm.txt |  |
| *_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5 | Composite (warp and affine) transform to map from MNI to T1 space |
| *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| *_hemi-L_inflated.surf.gii | left hemisphere inflated surface as gifti |
| *_midthickness.surf.gii | L/R hemisphere thickness as gifti |
| *_pial.surf.gii | L/R hemisphere pial surface as gifti |
| *_smoothwm.surf.gii | |
| *_label-CSF_probtissue.nii.gz | Tissue probability map CSF |
| *_label-GM_probtissue.nii.gz | Tissue probability map GM |
| *_label-WM_probtissue.nii.gz | Tissue probability map WM |
| - | - |
| **fmriprep/*/func/** | Default output spaces include fsnative, fsaverage, fsaverage5, MNI152NLin6Asym, MNI152NLin2009cAsym, T1w, func |
| *_AROMAnoiseICs.csv | AROMA ICs |
| *_boldref.nii.gz | |
| *_desc-brain_mask.nii.gz | |
| *_desc-confounds_timeseries.json | Time series confounds json |
| *_desc-confounds_timeseries.tsv | Time series confounds TSV |
| *_desc-MELODIC_mixing.tsv | |
| *_desc-preproc_bold.json | Preprocessed BOLD JSON sidecar | 
| *_desc-preproc_bold.nii.gz | Preprocessed BOLD image | 
| *_from-scanner_to-T1w_mode-image_xfm.txt | |
| *_from-T1w_to-scanner_mode-image_xfm.txt | |
| *_bold.func.gii | BOLD on surface as gifti |
| *_bold.func.json | BOLD on surface JSON sidecar |
| *_bold.dtseries.json | BOLD on surface as cifti JSON sidecar |
| *_bold.dtseries.nii | BOLD on surface as cifti (CIFTI = container for both volumetric data for subcortical and surface data for cortical timeseries) |
| *_space-MNI152NLin6Asym_desc-_desc-smoothAROMAnonaggr_bold.json | Preprocessed BOLD after AROMA deconfounding in MNI JSON sidecar |
| *_space-MNI152NLin6Asym_desc-_desc-smoothAROMAnonaggr_bold.nii.gz | Preprocessed BOLD after AROMA deconfounding in MNI JSON sidecar |
| - | - |
| **freesurfer/*/** |  |
| label/ | label files |
| mri/ | volumes |
| scripts/ | log files |
| stats/ | metric summary files |
| surf/ | surface files |

## Addressing dataset idiosyncrasies
We recommend to fit the pipeline to the individual dataset in terms of susceptibility distortion correction (SDC). 
### Fieldmap acquisition
If Fieldmap has been acquired fieldmap-based SDC is performed.
### Fieldmap-less acquisition
In case of a fieldmap-less acquisition waive SDC