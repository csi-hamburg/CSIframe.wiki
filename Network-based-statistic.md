Network-based statistic as implemented in MRTrix3's [connectomestats](https://mrtrix.readthedocs.io/en/latest/reference/commands/fixelcfestats.html)

## Pipeline description
* General linear model of connectomes

## Pipeline specific dependencies
### Pipelines which need to be run first
#### For structural connectomes
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing) (including the [QSIrecon](https://github.com/csi-hamburg/CSIframe/wiki/Structural-Connectome-Reconstruction) workflow)
#### For functional connectomes
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [fmriprep](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
* [xcpengine](https://github.com/csi-hamburg/CSIframe/wiki/Functional-Connectome-Reconstruction)
### Containers
* mrtrix3

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/statistics/statistics_nbs.sh

## Inputs
| Name | Content |
| - | - |
| **statistics/hypothesis_directory/** |  |
| contrast.txt  | Contrast file |
| design.txt  | Design matrix |
| files.txt | List containing file paths relative to hypothesis directory; length has to match that of design matrices |


## Outputs

| Name | Content |
| - | - |
| **statistics/hypothesis_directory/output** |  |
| beta\*.mif | Beta map, one per covariate per diffusion index |
| enhanced_t*.mif | |
| fwe_1mpvalue_t\*.mif | p-value map (FWE-corrected), one per contrast per diffusion index |
| null_contributions_t\*.mif | Null contributions map, one per contrast per diffusion index |
| null_dist_t\*.mif | Null distributions map, one per contrast per diffusion index |
| tvalue_effect_t\*.mif | t-value maps, one per contrast per diffusion index |
| uncorrected_pvalue_t\*.mif | Uncorrected p-value maps, one per contrast per diffusion index |
| Zstat_t\*.mif | z-statistic maps, one per contrast per diffusion index |

## Usage note
Contrast, design matrix and path list files need to be provided manually. Put into a specific hypothesis (e.g. `nbs_schaefer100_group_comparison_patients_controls`) directory within `data/statistics`, which you need to reference during submission. This pipeline can operate on any connectomes given they are correctly stored and the respective paths are provided. In case you want to perform statistics on connectomes provided by from qsiprep or xcpengine you should store them as a whitespace-separated matrix in a text file.

### Exemplary files
contrast.txt
```
1 -1 0 0 0 0
-1 1 0 0 0 0
```
design.txt
```
0 1 15 1 0 12.2
0 1 20 1 0 11.3
1 0 14 1 0 14.4
...
```
files.txt
```
../../../data/connectomics/derivatives/extracted_connectomes/100x7/sub-x_desc-100x7_structuralconnectome.csv
../../../data/connectomics/derivatives/extracted_connectomes/100x7/sub-y_desc-100x7_structuralconnectome.csv
../../../data/connectomics/derivatives/extracted_connectomes/100x7/sub-z_desc-100x7_structuralconnectome.csv
...
```

