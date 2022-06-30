Computation of global graph measures harnessing [Brain Connectivity Toolbox](https://sites.google.com/site/bctnet/home) as well as custom scripts from [Muldoon et al., 2016](https://complexsystemsupenn.com/s/SWP1.zip) and [Gu et al., 2015](https://complexsystemsupenn.com/s/controllability_code-smb8.zip) based on the structural and functional connectomes derived from other pipelines.

## Pipeline description
* Computation global graph measures
  * Connectivity
  * Normalized global efficiency
  * Normalized clustering coefficient
  * Small word propensity
  * Network density
  * Median weighted degree
  * Median average controllability
  * Median modal controllability
* Computation of measures per intrinsic functional (Yeo) network
  * Avg. intra-network connectivity
  * Avg. feeder connectivity
  * Avg. peripheral connectivity
  * Modularity
  * Segregation
* Computation of node-wise measures
  * Average controllability
  * Modal controllability

## Pipeline specific dependencies
### Pipelines which need to be run first
#### For structural connectome measures
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [qsiprep](https://github.com/csi-hamburg/CSIframe/wiki/Diffusion-MRI-Preprocessing) (including the [QSIrecon](https://github.com/csi-hamburg/CSIframe/wiki/Structural-Connectome-Reconstruction) workflow)
#### For functional connectome measures
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
* [fmriprep](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
* [xcpengine](https://github.com/csi-hamburg/CSIframe/wiki/Functional-Connectome-Reconstruction)
### Containers
None. As this pipeline relies on matlab, a matlab environment needs to be provided (e.g., `module load matlab`)


## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/connectomics/connectomics.m


## Outputs

Examplified for different atlas parcellations and processing steps

| Name | Content |
| - | - | 
| connectomics/*/ | |
| *_schaefer100x17_sc_sift_connectomics.csv | All graph measures derived from the sifted schaefer100x17 connectome provided by qsiprep as csv|
| *_schaefer200x17_fc_36pspkreg_connectomics.csv | All graph measures derived from the deconfounded (36pspkreg) schaefer200x17 connectome provided by xcpengine as csv |


## Usage note

As this pipeline requires 1 matlab license per job, the license limitations of our HCP need to be considered. Hence, the pipeline is conceptualized to run on group level (=1 job for all subjects). However, in contrast to other pipelines (e.g., for population template creation in FBA) this is not strictly necessary and just a precaution to prevent exhausting the license pool. We recommend to split the sample manually and run not more than 25 jobs at the same time. Here you can use the subsample submission, i.e., `bash -x 01_pipelines_submission.sh sub-x sub-y sub-z`. Please also mind your job limitations: typically your jobs will be terminated after 12-24h.

The pipeline will automatically consider all schaefer parcellation connectomes provided by qsiprep or xcpengine respectively. Connectomes will be extracted and propagated automatically from the output files (.mat) of the respective pipelines