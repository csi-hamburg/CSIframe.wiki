# Pipeline description
This pipeline contains the segmentation of WMH.

When starting this script from 01_pipelines_submission, some initial options can be set:
* the algorithm to use: currently available are:
  * [antsrnet](https://github.com/ANTsX/ANTsRNet)
  * [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) which is implemented in FSL
  * [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA). IMPORTANT: we had to apply some changes to the officially published scripts to have them running for us, they are available on the hummel cluster and uploaded in a [github-repository by Carola](https://github.com/carlo-may/LOCATE_updated-scripts)
  * [lga](https://www.applied-statistics.de/lst.html), part of the Lesion Segmentation Toolbox
  * [lpa](https://www.applied-statistics.de/lst.html), also part of the Lesion Segmentation Toolbox
  * [samseg](https://surfer.nmr.mgh.harvard.edu/fswiki/Samseg), implemented in Freesurfer
* for antsrnet, you can also choose between segmentation on bias-corrected or uncorrected FLAIR images. This option was set off for the other algorithms because 1) samseg, LGA and LPA do not recommend prior bias-correction; and 2) bianca and LOCATE need a training dataset as input and our training dataset is based on uncorrected FLAIR images. If you have different data and would like to have the option to do biascorrection, apply the following changes in the "bianca" or "LOCATE" section in the 01_pipelines_submission.sh script from 
    > echo "because the data are training data, no bias correction happened. Automatically set to NO."

    > BIASCORR=n; export BIASCORR

    to 

    > echo "do you want to perform bias-correction on the FLAIR image? (y/n)"

    > read BIASCORR; export BIASCORR

* in case you decided for bianca or LOCATE, there is an additional option to set indicating either training, validation or testing. See below or in the documentation of [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) / [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA) for further information.


## Pipeline specific dependencies
### Pipelines which need to be run first
* [WMH Segmentation: Preparation](https://github.com/csi-hamburg/CSIframe/wiki/WMH-Segmentation-1:-Preparation)
* [Functional-MRI-processing](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
### Containers
* fsl
* freesurfer
* mrtrix
* antsrnet
### Installation
* matlab

## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/wmh/wmh_02_segment.sh

## Inputs
The inputs needed for segmentation of WMH depend on the algorithm applied. 

| Algorithm | Required input | Name | Folder |
| - | - | - | - |
| [antsrnet](https://github.com/ANTsX/ANTsRNet) | **FLAIR image** (either bias-corrected or raw) | *raw:* *_FLAIR.nii.gz | raw_bids/*/anat/ |
| | | *bias-corrected:* *_desc-biascorr_FLAIR.nii.gz | wmh/*/anat/ | 
| | **T1 image in FLAIR space** | *_space-FLAIR_desc-preproc_T1w.nii.gz | wmh/*/anat/ | 
| [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) | **Brain-extracted T1 MNI template** | *tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) | $ENV_DIR/standard/ |
| | **Brain-extracted FLAIR** | *_desc-brain_FLAIR.nii.gz | wmh/*/anat/ |
| | **Preprocessed T1 registered in FLAIR'** | *_space-FLAIR_desc-preproc_T1w.nii.gz | wmh/*/anat/ |
| | *for training and validation:* **manual segmented mask** (required in FLAIR space) | *_DC_FLAIR_label4.nii.gz | $MAN_SEGMENTATION_DIR/*/anat/ |
| | *for validation:* **Masterfile** | masterfile.txt | wmh/sourcedata/BIANCA_training |
| | *for testing and validation:* **Classifier** | classifierdata | wmh/sourcedata/BIANCA_training (created during Bianca - training) |
| | *for validation:* **FLIRT warp from FLAIR to MNI space** | *_from-FLAIR_to-MNI_flirtwarp.txt | wmh/*/anat/ (is created in the BIANCA training and testing runs) |
| [lga](https://www.applied-statistics.de/lst.html) or [lpa](https://www.applied-statistics.de/lst.html) | **Preprocessed T1 registered in FLAIR in .nii format** | *_space-FLAIR_desc-preproc_T1w.nii | wmh/*/anat/ (pay attention that in the script, the absolute path is required) |
| | **FLAIR image in .nii format** | *_FLAIR.nii | wmh/*/anat/ (pay attention that in the script, the absolute path is required) |
| [samseg](https://surfer.nmr.mgh.harvard.edu/fswiki/Samseg) | **FLAIR image** | *_FLAIR.nii.gz | raw_bids/*/anat/ |
| | **T1 image in FLAIR space** | *_space-FLAIR_desc-preproc_T1w.nii.gz | wmh/*/anat/ | 
| [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA) | **Brain-extracted FLAIR image** | *_desc-brain_FLAIR.nii.gz | wmh/*/anat/ |
| | **Preprocessed T1 image in FLAIR space** | *_space-FLAIR_desc-preproc_T1w.nii.gz | wmh/*/anat/ |
| | **Brain mask in FLAIR space** | *_space-FLAIR_desc-brain_mask.nii.gz | wmh/*/anat/ |
| | **Distancemap** indicating distance to the ventricles. In FLAIR space | *_space-FLAIR_distancemap.nii.gz | wmh/*/anat/ |
| | **Segmentation**. Since LOCATE is an algorithm for local thresholding of probability masks, it needs as input a previously segmented WMH mask by one of the other algorithms. | *_space-FLAIR_desc-wmh_desc-[ALGORITHM]_mask_raw.nii.gz | wmh/*/anat/[ALGORITHM]/ |
| | *for training:* **manual segmented WMH mask** (required in FLAIR space) | *_DC_FLAIR_label4.nii.gz | $MAN_SEGMENTATION_DIR/*/anat/ |

For ALL algorithms, post-processing requires the filter mask created in [WMH-prep](https://github.com/csi-hamburg/CSIframe/wiki/WMH-Segmentation-1:-Preparation). The mask is named [...]_space-FLAIR_desc-brainwithoutribbon_mask.nii.gz and saved in the folder wmh/*/anat/

## Outputs
| Algorithm | Folder | Name | Content |
| - | - | - | - |
| all | wmh/*/anat/[ALGORITHM]/ | *_space-FLAIR_desc-masked_desc-wmh_desc-[ALGORITHM]_mask.nii.gz | WMH mask filtered, thresholded and binarized |
| all | wmh/*/anat/[ALGORITHM]/ | *_space-FLAIR_desc-wmh_desc-[ALGORITHM]_mask.nii.gz | Raw WMH probability mask |
| all | wmh/*/anat/[ALGORITHM]/ | *_space-FLAIR_desc-maskednothresh_desc-wmh_desc-${ALGORITHM}_mask.nii.gz | Probability WMH mask regionally filtered but not thresholded nor binarized |
| [antsrnet](https://github.com/ANTsX/ANTsRNet) with option biascorrection=yes | wmh/*/anat/[ALGORITHM]/ | *bias_mask.nii.gz | output as described above, but with antsrnet run on bias-corrected FLAIR instead of raw |
| [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) - training and testing | wmh/*/anat/ | *_from-FLAIR_to-MNI_flirtwarp.txt | FLIRT warp from FLAIR to MNI space |
| | | *_space-MNI_desc-brain_FLAIR.nii.gz | FLAIR registered to MNI space with FLIRT |
| [bianca](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BIANCA) - training | wmh/sourcedata/BIANCA_training | classifierdata & classifierdata_labels | Classifier which segments WMH |
| [LOCATE](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA) | | see for LOCATE-specific output the [Documentation](https://git.fmrib.ox.ac.uk/vaanathi/LOCATE-BIANCA) | |
| | wmh/derivatives/ | *_wmhvolume.csv | file containing the WMH volume. For each subject, an individual file is created |



# Addressing dataset idiosyncrasies
## Calculation on HPC
When the algorithm LOCATE, lpa or lga is used, a local installation of matlab is required. Matlab is not suitable to be used within a container because of licensing issues. 