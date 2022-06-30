Fixel-wise statistics of fixel indices employing connectivity-based fixel enhancement as implemented in MRTrix3's (fixelcfestats)[https://mrtrix.readthedocs.io/en/latest/reference/commands/fixelcfestats.html]

## Pipeline description
### Anatomical preprocessing
* General linear model of fixel statistics + connectivity-based fixel enhancement

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [fba 1-4](https://github.com/csi-hamburg/CSIframe/wiki/Fixel-Based-Analysis)
### Containers
* mrtrix3
* fsl

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/statistics/statistics_tfce_tbss.sh

## Inputs
| Name | Content |
| - | - |
| **statistics/hypothesis_directory/** |  |
| contrast_fd.txt  | Separate contrast files for FD, FC and FDC as respective statistics require specific covariates |
| contrast_fc.txt | |
| contrast fdc.txt| |
| design_fd.txt  | Separate contrast files for FD, FC and FDC as respective statistics require specific covariates |
| design_fc.txt  |  |
| design_fdc.txt  | |
| files.txt | List containing image file names; length has to match that of design matrices |


## Outputs

| Name | Content |
| - | - |
| **statistics/hypothesis_directory/stats_fd** |  |
| abs_effect_t\*.mif | Absolute effect map, one per contrast per diffusion index |
| beta\*.mif | Beta map, one per covariate per diffusion index |
| cfe_t*.mif | |
| directions.mif | File encoding fixel directions (part of every fixel directory) |
| fwe_1mpvalue_t\*.mif | p-value map (FWE-corrected), one per contrast per diffusion index |
| index.mif | Fixel indices (part of every fixel directory) |
| null_contributions_t\*.mif | Null contributions map, one per contrast per diffusion index |
| null_dist_t\*.mif | Null distributions map, one per contrast per diffusion index |
| std_dev.mif | STD map |
| std_effect_t\*.mif | , one per contrast per diffusion index |
| tvalue_effect_t\*.mif | t-value maps, one per contrast per diffusion index |
| uncorrected_pvalue_t\*.mif | Uncorrected p-value maps, one per contrast per diffusion index |
| Zstat_t\*.mif | Uncorrected p-value maps, one per contrast per diffusion index |

## Usage note
Contrast, design matrix and path list files need to be provided manually. Put into a specific hypothesis (e.g. `cfe_group_comparison_patients_controls`) directory within `data/statistics`, which you need to reference during submission.

### Exemplary files with fake content
contrast_fd.txt
```
1 -1 0 0 0 0
-1 1 0 0 0 0
```
design_fd.txt
```
0 1 15 1 0 12.2
0 1 20 1 0 11.3
1 0 14 1 0 14.4
...
```
files.txt
```
sub-x.mif
sub-y.mif
sub-z.mif
...
```

