Reconstruction of functional connectomes from rsfMRI data is achieved by utilising the `fc` module of [xcpEngine](https://xcpengine.readthedocs.io/).

## Pipeline description
The functional stream of xcpEngine operates on fMRIprep outputs (`*_space-MNI152NLin2009cAsym_desc-preproc_bold.nii.gz`) to perform denoising before functional connectome reconstruction. We decided for `AROMA+GSR` as the denoising strategy as it provides [superior performance in noise correction](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5483393/).

### Pipeline description
* ICA-AROMA
* Global signal regression
* Functional connectome reconstruction

## Code
https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/xcpengine/xcpengine.sh

## Outputs
Taken from [xcpengine documentation](https://fmriprep.org/en/stable/outputs.html).

### func

| Name | Content |
| - | - | 
| xcpengine/*/fcon/<atlas>/ | |
| *_network.txt | correlation matrix in vector form |
| *.net | Pajek adjacency |
| *_ts.1D | Nodal time series |
| xcpengine/*_<atlas>/ | |
| *.nii.gz | atlas in input BOLD space |


