# DWI Preprocessing

Preprocessing of MR diffusion imaging data leverages QSIprep - a preconfigured pipelining uniting most recent developments diffusion processing.

## Pipeline description
### Anatomical preprocessing
* N4 bias field correction
* Skull stripping
* Spatial normalization to MNI
* Tissue segmentation of CSF, WM and GM
### Diffusion preprocessing
* MP-PCA denoising 
* Gibbs unringing 
* N4 bias correction
* Intensity scaling
* Head-motion and eddy current correction 
* Susceptibility distortion correction



## Addressing dataset idiosyncrasies
We recommend to fit the pipeline to the individual dataset in terms of susceptibility distortion correction (SDC). 
### AP/PA acquired data
If DWI was acquired "blip-up/blip-down" (= ap/pa) Phase Encoding POLARity techniques (PEPOLAR, TOPUP) is the SDC method of choice. QSIprep recognizes existence of "blip-up/blip-down" acquired B0 zeroes and defaults to PEPOLAR without specificying it during the command call. 
### Non-AP/PA acquired data
In case B0s were acquired homogenously SyN SDC is used by providing the flags `--use-syn-sdc` and `--force-syn`