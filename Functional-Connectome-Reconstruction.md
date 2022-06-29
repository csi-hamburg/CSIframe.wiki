Reconstruction of functional connectomes from rsfMRI data is achieved by utilising the `fc` module of [xcpEngine](https://xcpengine.readthedocs.io/).

## Pipeline description
* ICA-AROMA
* Global signal regression
* Functional connectome reconstruction

The functional stream of xcpEngine operates on fMRIprep outputs (`*_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz`) to perform denoising before functional connectome reconstruction. We decided for `AROMA+GSR` as the denoising strategy as it provides [superior performance in noise correction](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5483393/).

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [fmriprep](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
### Containers
* xcpengine

## Code
https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/xcpengine/xcpengine.sh

## Outputs
Based on [xcpengine documentation](https://fmriprep.org/en/stable/outputs.html).
| Name | Content |
| - | - | 
| **xcpengine/*/fcon/atlas/** | |
| *_network.txt | correlation matrix in vector form |
| *.net | Pajek adjacency |
| *_ts.1D | Nodal time series |
| xcpengine/*_atlas/ | |
| *.nii.gz | atlas in input BOLD space |


