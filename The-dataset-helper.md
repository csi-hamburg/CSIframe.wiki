The dataset helper is designed to help with annoying and laborious data logistics tasks. If you have a raw DICOMs dataset you can start from here.

|Helper script|Functionality|
|-|-|
|finalize_superdataset| Checks existence of code/ and establishes data/ and envs/ within superdataset |
| add_ses_dcm | add session directory into DICOM directory ready for import; from `dataset_with_dicoms/subjects/sequences/dicoms` to `dataset_with_dicoms/subjects/ses-1/sequences/dicoms` which is required for the remaining workflow |
| import_dcms | imports DICOMs into `data/dicoms/` + zipping for manageability purposes making DICOMS readily digestible for the `bidsify` pipeline |
| import_subdataset | helps to import precomputed dataset to `data/<subdataset>` efficiently |
| convert_containers | As singularity containers are required to run as sandboxes on our HPC this function helps to sequentally unpack them |
| missing_outputs | quantifies a file missing from outputs; e.g., you can look in how many subjects a file ending on .tck is missing |
| if_in_s3 | check if certain file is in s3 storage and quantify amount |
| qa_missings | quantify amount of missing benchmark files of our pipelines |