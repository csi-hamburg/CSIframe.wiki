Free-water elimination in diffusion MRI and estimation of scalar diffusion tensor imaging measures based on free-water corrected and negative eigenvalue corrected tensors. The free-water imaging algorithm was developed by Ofer Pasternak and Fan Zhang (Pasternak et al. 2009, Magnetic Resonance in Medicine).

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
| *_desc-preproc_dwi_desc-mrconvert.bval | B-values used for tensor estimation |
| *_desc-preproc_dwi_desc-mrconvert.bvec | B-vectors used for tensor estimation |
| *_FW.nii.gz | Free-water map |
| *_desc-FWCorrected_tensor.nii.gz | The tensor map after correcting for free-water |
| *_NegativeEigMap.nii.gz | Map (mask) of voxels with negative DTI eigenvalues |
| *_desc-DTINoNeg_tensor.nii.gz | The tensor map after correcting for negative DTI eigenvalues but before correcting for free-water |
| *_desc-dwi_from-T1w_to-MNI_Composite.h5 | Composite (warp and affine) transform to transform free-water imaging derived maps into MNI space |
| *_desc-DTINoNeg_FA.nii.gz | Conventional DTI derived FA |
| *_desc-DTINoNeg_L1.nii.gz | Conventional DTI derived AD |
| *_desc-DTINoNeg_MD.nii.gz | Conventional DTI derived MD |
| *_desc-DTINoNeg_RD.nii.gz | Conventional DTI derived RD |
| *_desc-FWcorrected_FA.nii.gz | Free-water imaging derived FA |
| *_desc-FWcorrected_L1.nii.gz | Free-water imaging derived AD |
| *_desc-FWcorrected_MD.nii.gz | Free-water imaging derived MD |
| *_desc-FWcorrected_RD.nii.gz | Free-water imaging derived RD |

## Addressing dataset idiosyncrasies

