Fixel-Based Analysis pipeline implemented based on developers' [recommendations](https://mrtrix.readthedocs.io/en/latest/fixel_based_analysis/st_fibre_density_cross-section.html). The pipeline produces fixel and voxel maps of fiber density, fiber cross-section, fiber density and cross-section, as well as complexity. Morever, [TractSeg](https://github.com/MIC-DKFZ/TractSeg) is used for deep-learning based tract segmentation of whole-brain tractograms.

## Pipeline description
* Multi-tissue fiber response function estimation
* Constrained sperical deconvolution (SDC) and estimation of fiber orientation distributions (FOD)
* FOD intensity normalization
* Creation of a study-specific unbiased FOD template
* Non-linear registration of individual FOD images to template space
* Fixel segmentation on FOD template
* Probabilistic whole-brain tractography and SDC informed filtering of whole-brain tractograms
* Tract segmentation
* Derivation of fixel metrics (FD, FC, FDC) and assignment to template fixels for statistical analysis
* Derivation of fixel metrics, including complexity, on the voxel-level
* Registration of free-water imaging output to FOD template space
* Extraction of averaged imaging metrics for each white matter tract

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing)
* [freewater](https://github.com/csi-hamburg/CSIframe/wiki/Free-Water-Imaging)
* Previous fba steps
### Containers and code
* mrtrix3
* mrtrix3tissue
* tractseg-master
* fsl

## Code

* [fba_1.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_1.sh)
* [fba_2.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_2.sh)
* [fba_3.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_3.sh)
* [fba_4.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_4.sh)
* [fba_5.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_4.sh)
* [fba_6.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/fba/fba_4.sh)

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
| **fba/*/dwi/** | Default output spaces include T1w, FOD template, and MNI (FSL_HCP1065_FA_1mm) |
| *_desc-upsampled_dwi.mif.gz | Preprocessed DWI upsampled to 1.25x1.25x1.25 mm^3 |
| *_desc-upsampled_desc-brain_mask.nii.gz | Upsampled brain mask of DWI |
| - | - |
| *_space-T1w_desc-responsemean_desc-preproc_desc-csfFODdhollander2019_ss3tcsd.txt | CSF response function |
| *_space-T1w_desc-responsemean_desc-preproc_desc-gmFODdhollander2019_ss3tcsd.txt | Gray matter response function |
| *_space-T1w_desc-responsemean_desc-preproc_desc-wmFODdhollander2019_ss3tcsd.txt | White matter response function |
| *_space-T1w_desc-responsemean_desc-preproc_desc-csfFODmtnormed_ss3tcsd.mif.gz | Intensity normalized CSF FOD image |
| *_space-T1w_desc-responsemean_desc-preproc_desc-gmFODmtnormed_ss3tcsd.mif.gz | Intensity normalized gray matter FOD image |
| *_space-T1w_desc-responsemean_desc-preproc_desc-wmFODmtnormed_ss3tcsd.mif.gz | Intensity normalized white matter FOD image |
| - | - |
| *_from-subject_to-fodtemplate_warp.mif | Non-linear warp from native to FOD template space |
| *_from-fodtemplate_to-subject_warp.mif | Non-linear warp from FOD template to native space |
| *_space-fodtemplate_desc-wmFODmtnormed_ss3tcsd.mif.gz | WM FOD image in FOD template space |
| *_space-fodtemplate_desc-brain_mask.nii.gz | Brain mask in FOD template space |
| - | - |
| \*\_space-fodtemplate_desc-DTINoNeg_\* | Conventional scalar DTI maps in FOD template space |
| \*\_space-fodtemplate_desc-FWcorrected_\* | Free-water corrected scalar DTI maps in FOD template space |
| *_space-fodtemplate_FW.nii.gz | Free-water map in FOD template space |
| \*\_space-fodtemplate_desc-voxelmap_\* | Voxel maps of fixel metrics in FOD template space |
| \*\_space-MNI_desc-voxelmap_\* | Voxel maps of fixel metrics in MNI space |
| - | - |
| **fba/derivatives/template** |  |
| wmfod_template.mif | Study-specific white matter FOD template |
| wmfod_template_mask.mif | Mask for FOD template |
| template_tractogram_20_million.tck | Unfiltered whole-brain tractogram based on white matter FOD template |
| template_tractogram_20_million_sift.tck | Filtered whole-brain tractogram based on white matter FOD template |
| - | - |
| **fba/derivatives/fa_template** |  |
| FA_averaged_in_mni.nii.gz | Averaged FA map in MNI space |
| FA_averaged.nii.gz | Averaged FA map in FOD template space |
| - | - |
| **fba/derivatives/fixelmask** |  |
| 06_fixelmask_final | Final fixel mask to be used for statistical analysis |
| - | - |
| **fba/derivatives/temp2mni** |  |
| Schaefer2018_*Parcels_*Networks_order_FSLMNI152_space-fodtemplate_1mm.nii.gz | Schaefer atlas parcellations- in FOD template space |
| TEMP2MNI_InverseComposite.h5 | Warp from FSLMNI152 to FOD template space derived through registration of mean FA |
| - | - | 
| **fba/derivatives/responsemean** | Contains group average tissue response functions |
| - | - |
| **fba/derivatives/matrix** | Contains fixel connectivity matrix used for smoothing fixel metrics |
| - | - |
| **fba/derivatives/fd_smooth** | Fixel direcotory containing smoothed FD fixel maps |
| **fba/derivatives/fdc_smooth** | Fixel direcotory containing smoothed FDC fixel maps |
| **fba/derivatives/log_fc_smooth** | Fixel direcotory containing smoothed Log. FC fixel maps |


## Addressing dataset idiosyncrasies
Choosing appropriate thresholds in creating the fixel mask is crucial and may be dataset dependent. 
