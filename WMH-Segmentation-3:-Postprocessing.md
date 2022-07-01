# Pipeline description
This pipeline contains the postprocessing of the segmented WMH.

## Pipeline specific dependencies
### Pipelines which need to be run first
* [WMH Segmentation: Preparation](https://github.com/csi-hamburg/hummel_processing/wiki/WMH-Segmentation-1:-Preparation)
* [WMH Segmentation](https://github.com/csi-hamburg/hummel_processing/wiki/WMH-Segmentation-2)
* [fmriprep](https://github.com/csi-hamburg/hummel_processing/wiki/Functional-MRI-Processing)
* [qsiprep](https://github.com/csi-hamburg/hummel_processing/wiki/Structural-Connectome-Reconstruction)
### Containers
* fsl
* freesurfer
* mrtrix
* antsrnet
### Additional data
* [tpl-MNI152NLin2009cAsym templates from templateflow](https://github.com/templateflow/tpl-MNI152NLin2009cAsym) - save this in $ENV_DIR/standard/

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/wmh/wmh_04_postproc.sh

## Inputs
| Name | Content |
| - | - |

## Outputs
| Name | Content |
| - | - |


## Initial start
This script works with data from the AWS client. Since the aws-client cannot deal with more than one download at the same time, we have to run the script sequentially and not in parallel. This also means that we cannot run all subjects at the same time (because that would take more than maximum time limit of 2 days) but have to start them in blocks. Therefore, this script needs a list of subjects as input. You can start the script by running "01_pipelines_submission.sh $(cat $SUBJECTLIST)". You can automatically generate lists of 100 subjects from all subjects by running 01_pipelines_submission.sh with the command "04_postproc_define_subs". This command takes all subjects and creates lists with 100 subjects. If you want to change the number of subjects per list, just change the SUBJS_PER_NODE in the 01_pipelines_submission.sh in both the "04_postproc_define_subs" step AND in the "04_postproc" step.

# Applied commands
Anatomy of this script:
This script registers the WMH masks in MNI and T1 space, creates maps for periventricular and deep WMH 
- Registration of WMH segmentation in T1 and MNI space
- create deep and periventricular WMH
- create normal-appearing white matter masks
- Register segmentation into T1-acpc-MNI space (the space in which the connectome by qsiprep is)
- create disconnectome
- read out WMH volume
- Lesion Filling of T1

## Registration of WMH segmentation in T1 and MNI space

## create deep and periventricular WMH
## create normal-appearing white matter masks
## Register segmentation into T1-acpc-MNI space (the space in which the connectome by qsiprep is)
## create disconnectome
## read out WMH volume
## Lesion Filling of T1



# Output