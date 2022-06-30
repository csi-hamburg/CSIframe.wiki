Voxel-wise statistics of diffusion indices employing threshold-free cluster enhancement as implemented in MRTrix3's (mrclusterstats)[https://mrtrix.readthedocs.io/en/latest/reference/commands/mrclusterstats.html]

## Pipeline description
### Anatomical preprocessing
* TFCE
* Computation of proportion of significant voxels

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [freewater](https://github.com/csi-hamburg/CSIframe/wiki/Free-Water-Imaging)
* [fba](https://github.com/csi-hamburg/CSIframe/wiki/Fixel-Based-Analysis)
* [tbss_fixel](https://github.com/csi-hamburg/CSIframe/wiki/Tract-Based-Spatial-Statistics)
### Containers
* mrtrix3
* fsl

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/statistics/statistics_tfce_tbss.sh

## Inputs
| Name | Content |
| - | - |
| **statistics/hypothesis_directory/** |  |
| contrast_tbss_fba.txt | Separate contrast file for FC and FDC as these require to add intracranial volume as a confounder |
| contrast_tbss.txt  | Contrast file |
| design_tbss_fba.txt  | Separate design file for FC and FDC as these require to add intracranial volume as a confounder |
| design_tbss.txt  | Design file |
| files_* | List containing paths to image files; length has to match that of design_tbss.txt (mind for FC and FDC that of design_tbss_fba.txt) |


## Outputs
Based on the [qsiprep documentation](https://qsiprep.readthedocs.io/en/latest/preprocessing.html#preprocessed-data-qsiprep-derivatives).

| Name | Content |
| - | - |
| **statistics/hypothesis_directory/** |  |
| stats_\*abs_effect_t\*.mif | Absolute effect map, one per contrast per diffusion index |
| stats_\*beta\*.mif | Beta map, one per covariate per diffusion index |
| stats_\*fwe_1mpvalue_t\*.mif | p-value map (FWE-corrected), one per contrast per diffusion index |
| stats_\*null_contributions_t\*.mif | Null contributions map, one per contrast per diffusion index |
| stats_\*null_dist_t\*.txt | Null distributions map, one per contrast per diffusion index |
| stats_*std_dev.mif | STD map |
| stats_\*std_effect_t\*.mif | , one per contrast per diffusion index |
| stats_\*tabs_effect_t\*.mif | , one per contrast per diffusion index |

## Usage note
Contrast (contrast_tbss.txt, contrast_tbss_fba.txt), design matrix (design_tbss.txt, design_tbss_fba.txt) and path list (files_fw.txt, ...) files need to be provided manually. Put into a specific hypothesis (e.g. `tfce_tbss_group_comparison_patients_controls`) directory within `data/statistics`, which you need to reference during submission.

### Exemplary files with fake content
contrast_tbss.txt
```
1 -1 0 0 0 0
-1 1 0 0 0 0
```
design_tbss.txt
```
0 1 15 1 0 12.2
0 1 20 1 0 11.3
1 0 14 1 0 14.4
...
```
files_fw.txt
```
../../../data/tbss_fixel/sub-x/ses-1/dwi/sub-x_ses-1_space-fodtemplate_desc-skeleton_FW.nii.gz
../../../data/tbss_fixel/sub-y/ses-1/dwi/sub-y_ses-1_space-fodtemplate_desc-skeleton_FW.nii.gz
../../../data/tbss_fixel/sub-z/ses-1/dwi/sub-z_ses-1_space-fodtemplate_desc-skeleton_FW.nii.gz
...
```

