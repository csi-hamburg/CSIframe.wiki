# Pipeline description
This pipeline contains the segmentation of WMH.

## Pipeline specific dependencies
### Pipelines which need to be run first
* [WMH Segmentation: Preparation](https://github.com/csi-hamburg/hummel_processing/wiki/WMH-Segmentation-1:-Preparation)
* [Functional-MRI-processing](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing)
### Containers
* fsl
* freesurfer
* mrtrix
* antsrnet

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/wmh/wmh_02_segment.sh

## Inputs
| Name | Content |
| - | - |

## Outputs
| Name | Content |
| - | - |

# Initial start
When starting this script from 01_pipelines_submission, some initial options can be set:
* the algorithm to use: currently available are:
  * [antsrnet](https://github.com/ANTsX/ANTsRNet)
  * [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) which is implemented in FSL
  * [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA). IMPORTANT: we had to apply some changes to the officially published scripts to have them running for us, they are available on the hummel cluster and uploaded in a [github-repository by carlo-may](https://github.com/carlo-may/LOCATE_updated-scripts)
  * [lga](https://www.applied-statistics.de/lst.html), part of the Lesion Segmentation Toolbox
  * [lpa](https://www.applied-statistics.de/lst.html), also part of the Lesion Segmentation Toolbox
  * [samseg](https://surfer.nmr.mgh.harvard.edu/fswiki/Samseg), implemented in Freesurfer
* for antsrnet, you can also choose between segmentation on bias-corrected or uncorrected FLAIR images. This option was set off for the other algorithms because 1) samseg, LGA and LPA do not recommend prior bias-correction; and 2) bianca and LOCATE need a training dataset as input and our training dataset is based on uncorrected FLAIR images. If you have different data and would like to have the option to do biascorrection, apply the following changes in the "bianca" or "LOCATE" section in the 01_pipelines_submission.sh script from 
    > echo "because the data are training data, no bias correction happened. Automatically set to NO."

    > BIASCORR=n; export BIASCORR

    to 

    > echo "do you want to perform bias-correction on the FLAIR image? (y/n)"

    > read BIASCORR; export BIASCORR

* in case you decided for bianca or LOCATE, there is an additional option to set indicating either training, validation or testing. See below or in the documentation of [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) / [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA) for further information

# Applied commands
Anatomy of this script: the script contains one big if-statement, each condition representing one algorithm which is applied on all data.

# Output
For each algorithm, the output has the same name (${1}_ses-${SESSION}_space-FLAIR_desc-wmh_desc-${ALGORITHM}_mask.nii.gz) and is located in a subdirectory within the subjectdir. For example, for subject 001, the output is saved in subject001/SESSION/anat/ALGORITHM_name/sub001_SESSION_space-FLAIR_desc-wmh_desc-${ALGORITHM}_mask.nii.gz. This final mask is a binarized mask.