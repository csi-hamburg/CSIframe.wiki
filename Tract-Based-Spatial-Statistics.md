FSL's [Tract-Based Spatial Statistics](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/TBSS) (TBSS) pipeline derives a common white matter skeleton for voxel-wise or region of interest analysis (global/atlas-based) of diffusion MRI metrics. Here, we implement the registration to a standard space (FSL_HCP1065_FA_1mm) and, alternatively, to a study-specific FOD template space derived through the [Fixel-Based Analysis pipeline](https://github.com/csi-hamburg/CSIframe/wiki/Fixel-Based-Analysis)

## Pipeline description
* Registration, eroding and zeroing of end slices
* Creation of mean FA and skeletonization 
* Projection of diffusion metrics on skeleton, overlay creation and ROI readout
* Merging of skeletons and quality assessment

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing)
* [freewater](https://github.com/csi-hamburg/CSIframe/wiki/Free-Water-Imaging)
* [fba](https://github.com/csi-hamburg/CSIframe/wiki/Fixel-Based-Analysis) for fixel-branch
### Containers/code
* mrtrix3
* fsl
* stats.py                                           
* report.py
* csi-miniconda  

## Code

* [tbss_1.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/tbss/tbss_1.sh)
* [tbss_2.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/psmd/tbss_2.sh)
* [tbss_3.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/psmd/tbss_3.sh)
* [tbss_4.sh](https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/psmd/tbss_4.sh)

## Inputs

| Name | Content |
| - | - |
| **freewater/*/dwi/** | For MNI branch of tbss pipeline |
| *_space-MNI_desc-DTINoNeg_FA.nii.gz | Conventional FA map in MNI space |
| *_space-T1w_desc-DTINoNeg_FA.nii.gz  | Conventional FA map in native space (only needed when FA map is not available in MNI space |
| \*\_space-\*\_desc-DTINoNeg_\* | Other conventional DTI modalities in MNI or native space: L1, MD, RD |
| \*\_space-\*\_desc-FWcorrected_\* | Free-water imaging modalities in MNI or native space: FA, L1, MD, RD |
| *\_space-\*_FW.nii.gz | FW map in MNI or native space |
| -  | - |
| **fba/*/dwi/** | For fixel branch of tbss pipeline |
| *_space-fodtemplate_desc-DTINoNeg_FA.nii.gz | Conventional FA map in FOD template space |
| \*\_space-fodtemplate_desc-DTINoNeg_\* | Other conventional DTI modalities in FOD template space: L1, MD, RD |
| \*\_space-fodtemplate_desc-FWcorrected_\* | Free-water imaging modalities in FOD template space: FA, L1, MD, RD |
| *\_space-fodtemplate_FW.nii.gz | FW map in FOD template space |
| *\_space-fodtemplate_desc-voxelmap_\* | Fixel metrics on voxel level in FOD template space |

## Outputs

| Name | Content |
| - | - |
| **tbss_mni/*/dwi/** or **tbss_fixel/*/dwi/** |  |


## Addressing dataset idiosyncrasies
