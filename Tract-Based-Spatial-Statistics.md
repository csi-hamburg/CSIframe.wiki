FSL's [Tract-Based Spatial Statistics](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/TBSS) (TBSS) pipeline derives a common white matter skeleton for voxel-wise or region of interest analysis (global/atlas-based) of diffusion MRI metrics. Here, we implement the registration to standard space (FSL_HCP1065_FA_1mm) and, alternatively, to a study-specific FOD template derived through the [Fixel-Based Analysis pipeline](https://github.com/csi-hamburg/CSIframe/wiki/Fixel-Based-Analysis).

## Pipeline description
* Registration, eroding and zeroing of end slices
* Creation of mean FA and skeletonization 
* Projection of diffusion metrics on skeleton, overlay creation and ROI readout
* Merging of skeletons and quality report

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
| \*\_space-fodtemplate_desc-FWcorrected_\* | Free-water imaging modalities in FOD template space: FA-t, L1-t, MD-t, RD-t |
| *\_space-fodtemplate_FW.nii.gz | FW map in FOD template space |
| *\_space-fodtemplate_desc-voxelmap_\* | Fixel metrics on voxel level in FOD template space |

## Outputs

| Name | Content |
| - | - |
| **tbss_mni/*/dwi/** or **tbss_fixel/*/dwi/** |  |
| \*\_desc-eroded_desc-DTINoNeg_\*.nii.gz | Registered and eroded conventional DTI metric map (FA, L1, MD, RD) |
| \*\_desc-eroded_desc-FWcorrected_\*.nii.gz | Registered and eroded free-water imaging metric map (FA-t, L1-t, MD-t, RD-t) |
| \*\_desc-eroded_FW.nii.gz | Registered and eroded free-water map |
| \*\_desc-eroded_desc-voxelmap_\*.nii.gz | Registered and eroded fixel metrics maps (complexity, fd, fdc, logfc) |
| - | - |
| \*\_desc-eroded_desc-brain_desc-DTINoNeg_\*.nii.gz | Registered, eroded and masked (using mean FA mask) conventional DTI metric map (FA, L1, MD, RD) |
| \*\_desc-eroded_desc-brain_desc-FWcorrected_\*.nii.gz | Registered, eroded and masked (using mean FA mask) free-water imaging metric map (FA-t, L1-t, MD-t, RD-t) |
| \*\_desc-eroded_desc-brain_FW.nii.gz | Registered, eroded and masked (using mean FA mask) free-water map |
| \*\_desc-eroded_desc-brain_desc-voxelmap_\*.nii.gz | Registered, eroded and masked fixel metrics maps (complexity, fd, fdc, logfc) |
| - | - |
| \*\_desc-skeleton_desc-DTINoNeg_\*.nii.gz | White matter skelton of conventional DTI metric (FA, L1, MD, RD) |
| \*\_desc-skeleton_desc-FWcorrected_\*.nii.gz | White matter skelton of free-water imaging metric (FA, L1, MD, RD) |
| \*\_desc-skeleton_FW.nii.gz | White matter skelton of free-water metric |
| \*\_desc-skeleton_desc-voxelmap_\*.nii.gz | White matter skelton of fixel metric (complexity, fd, fdc, logfc) |
| - | - |
| \*\_desc-skeleton_desc-DTINoNeg_\*_overlay.png | Overlay of white matter skelton of conventional DTI metric (FA, L1, MD, RD) on whole-brain map |
| \*\_desc-skeleton_desc-FWcorrected_\*_overlay.png | Overlay of white matter skelton of free-water imaging metric (FA-t, L1-t, MD-t, RD-t) on whole-brain map |
| \*\_desc-skeleton_FW_overlay.png | Overlay of white matter skelton of free-water metric on whole brain map |
| \*\_desc-skeleton_desc-voxelmap_\*_overlay.png | Overlay of white matter skelton of fixel metric (complexity, fd, fdc, logfc) on whole brain map |
| - | - |
| **tbss_mni/derivatives/*/dwi/** or **tbss_fixel/derivatives/*/dwi/** |  |
| \*\_desc-DTINoNeg_\*\_report.html/pdf | HTML and PDF report containing all overlays, boxplots and histograms for the respective DTI metric (can be used for QA) |
| \*\_desc-FWcorrected_\*\_report.html/pdf | HTML and PDF report containing all overlays, boxplots and histograms for the respective free-water imaging metric (can be used for QA) |
| \*\_FW_report.html/pdf | HTML and PDF report containing all overlays, boxplots and histograms for free-water (can be used for QA) |
| \*\_desc-voxelmap_\*\_report.html/pdf | HTML and PDF report containing all overlays, boxplots and histograms for the fixel metric (can be used for QA) |
| \*\_desc-skeleton_means.csv | CSV file containing imaging metrics averaged across the entire white matter skeleton (fixel branch) |
| \*\_desc-skeleton_label-JHU_desc-ROIs_means.csv | CSV file containing imaging metrics averaged across JHU atlas regions and the entire white matter skeleton (MNI branch) |
| sub-all_ses-\*\_space-\*\_desc-skeleton_\*\.nii.gz | 4D image containing skeletons of each subject (or those selected via merge list) for each diffusion metric separately |
| *_desc-DTINoNeg_FA.nii.gz | 4D image containing all preprocessed FA images |
| *_desc-meanFA_mask.nii.gz | Brain mask (intersection of brain masks of all subjects) |
| *_desc-brain_desc-DTINoNeg_FA.nii.gz | 4D image containing all preprocessed FA images masked |
| *_desc-brain_desc-DTINoNeg_FA.nii.gz | Final mean FA image which is used for skeletonization |
| *_desc-skeleton_desc-mean_desc-DTINoNeg_FA.nii.gz | White matter skeleton of mean FA image |
| *_desc-skeleton_desc-meanFA_desc-mask_distancemap.nii.gz | Distance map used for projection of voxel values on skeleton |


## Addressing dataset idiosyncrasies
In case of very large datasets, merging all FA images and skeletons in one 4D image may result in RAM error. Therefore, when more than 700 cases are processed, an iterative approach is followed. Depending on the capacities of your system you may want to adapt this number.
### Choosing the right branch
If you want to use a study-specific template and are interested in FBA analysis, anyways, you want to go for the fixel branch during submission. Otherwise, standard TBSS with registration to an MNI template may suit your needs.
### Choosing the right FA threshold for your skeleton
Have a look at your data to see what thershold works best for you (default: FA>0.2)
