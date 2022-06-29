Bidsification and anonymization of raw DICOMS utilizing heudiconv (https://github.com/nipy/heudiconv), aslbids (https://github.com/PennLINC/aslbids) and pydeface (https://github.com/poldracklab/pydeface/)

## Pipeline description
### General pipeline
* Bidsification
* Defacing
### ASL branch
* Merge separate ASL and M0 scans
* Add extra metadata to JSON sidecar necessary for ASLprep/BIDS standard
* Edit scans.tsv file to reflect available asl data 

## Pipeline specific dependencies
### Pipelines which need to be run first
* DICOM import with dataset_helper.sh
* definition of heuristic file
* definition of metadataextra file (for ASL only)
### Containers / code
* heudiconv
* pydeface
* csi-miniconda (python)       
* fsl
* edit_aslbids.py
* handle_scanstsvfile.py 

## Code

https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/bidsify/bidsify.sh

## Inputs
| Name | Content |
| - | - |
| **data/dicoms/** | |
| \*/ses-*.tar | tar balls containing all available DICOMS for each subject and session separately |
| - | - |
| **envs/bidsify/** | |
| heudiconv_*.json | heudiconv heuristic defining the dictionary for dicom to nifti conversion and naming according to BIDS standard |
| metadataextra_*.json | extra metadata for JSON sidecar necessary for ASLprep |



## Outputs
Depends on the modalities defined in the heuristic file. The different modalities are grouped according to the scheme below.

| Name | Content |
| - | - |
| **raw_bids/sub-\*/ses-\*/anat/** | Contains anatomical images including T1, T2, FLAIR |
| - | - |
| **raw_bids/sub-\*/ses-\*/dwi/** | Contains DWI |
| - | - |
| **raw_bids/sub-\*/ses-\*/func/** | Contains fMRI |
| - | - |
| **raw_bids/sub-\*/ses-\*/perf/** | Contains perfusion MRI including ASL |


## Addressing dataset idiosyncrasies
It is crucial to correctly set up the heuristic file (for a nice tutorial see: https://neuroimaging-core-docs.readthedocs.io/en/latest/pages/heudiconv.html) and metadataextra file. For the latter consult with your MR expert to obtain sequence details not contained in DICOM headers.
### Multi-delay pCASL
ASLprep (version 0.2.7) expects the PostLabelingDelay metadata field to contain only unique post labeling delay values in the order they were acquired/stored in the merged *asl.nii.gz file. Eventually, the array gets expanded according to the total number of volumes stored in *asl.nii.gz (https://github.com/PennLINC/aslprep/blob/ce1ed4a8fa23f64aaa7d6bb0977582586e6a7039/aslprep/interfaces/cbf_computation.py#L318)
