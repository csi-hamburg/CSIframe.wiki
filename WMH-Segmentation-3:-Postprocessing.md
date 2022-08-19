# Pipeline description
This pipeline contains the postprocessing of the segmented WMH.

Anatomy of this script:
- Registration of WMH segmentation to T1 and MNI space
- create deep and periventricular WMH
- create normal-appearing white matter masks
- Register segmentation into T1-acpc-MNI space (the space in which the connectome by qsiprep is)
- create disconnectome
- read out WMH volume
- Lesion Filling of T1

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
| Folder | Name | Content |
| - | - | - |
| **fmriprep/*/anat/** | *_desc-preproc_T1w.nii.gz | Preprocessed T1w |
| | *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 | Composite (warp and affine) transform to transform T1w into MNI space |
| | *_space-MNI152NLin2009cAsym_desc-preproc_T1w.nii.gz | The from QSIprep to MNI registered T1 image. Note: QSIprep registers the preprocessed T1 into an acpc alignment space, from which we register it into MNI space. |
| **$ENV_DIR/standard/** | tpl-MNI152NLin2009cAsym_res-01_desc-brain_T1w.nii.gz | MNI T1 brain-extracted template (Download [here](https://github.com/templateflow/tpl-MNI152NLin2009cAsym)) |
| **wmh/*/anat/** | *_from-T1_to-FLAIR_InverseComposite.h5 | Warp (rigid registration) from FLAIR to T1w space |
| | *_space-T1_desc-ventricle_mask.nii.gz | Ventricle mask, as segmented by Freesurfer recon-all. |
| | *_desc-wm_mask.nii.gz | Ventricle mask, as segmented by Freesurfer recon-all. Available in T1, FLAIR and MNI space. For this pipeline, also needed in all three spaces. |
| | *_desc-wmperi_mask.nii.gz | Mask of the periventricular white matter. Available in T1, FLAIR and MNI space, and also necessary in all three spaces for this pipeline. This mask also includes the ventricles, since the ventricle mask is rather rough and eventually cuts out caps of the periventricular white matter - a region that is important to be included in the WMH segmentation. |
| | *_desc-wmdeep_mask.nii.gz | Mask of the deep white matter. Available in T1, FLAIR and MNI space, and also needed in all three spaces for this pipeline. |
| **wmh/*/anat/[ALGORITHM]/** | *_space-FLAIR_desc-masked_desc-wmh_desc-[ALGORITHM]_mask.nii.gz | WMH mask filtered, thresholded and binarized |
| **qsiprep/*/anat/** | *_desc-preproc_T1w.nii.gz | Although the same name, this is not the same preprocessed T1 as the one in the fmriprep folder. QSIprep registers the T1 into an acpc alignment space, the T1 is therefore not in its native space anymore. |
| originally here: **qsirecon/*/anat/**, saved on the longterm storage due to large files | *_acq-AP_space-T1w_desc-preproc_space-T1w_desc-tracks_ifod2.tck | Whole-brain tractography |
| | *_acq-AP_space-T1w_desc-preproc_space-T1w_desc-siftweights_ifod2.csv | Weights for the whole-brain tractogram |
| | *_acq-AP_space-T1w_desc-preproc_space-T1w_desc-schaefer[100,200,400]x7_atlas.mif.gz | Parcellation of the Schaefer atlas. Available in different parcellated resolutions, in this case 100, 200 and 400 regions. |

## Outputs
| Folder | Name | Content |
| - | - | - |
| **wmh/*/anat/[ALGORITHM]/** | *_space-[T1,MNI,T1acpc]_desc-masked_desc-wmh_desc-${ALGORITHM}_mask.nii.gz | Binary WMH mask registered into T1/MNI space. Additionally available in the T1acpc space, which is created by qsiprep and in which the qsiprep output (such as the whole brain tractography) is natively in. |
| | *_desc-masked_desc-wmhperi_desc-${ALGORITHM}_mask.nii.gz | Binary WMH mask only including lesions in the periventricular white matter. Available in FLAIR, T1 and MNI space. |
| | *_desc-masked_desc-wmhdeep_desc-${ALGORITHM}_mask.nii.gz | Binary WMH mask only including lesions in the deep white matter. Available in FLAIR, T1 and MNI space. |
| | *_desc-masked_desc-nawm_desc-${ALGORITHM}_mask.nii.gz | Binary normal-appearing white matter mask (white matter without WMH). Available in FLAIR, T1 and MNI space. |
| | *_acq-AP_space-T1w_desc-preproc_space-T1w_desc-WMHconnectome_ifod2.tck | The tractography file of a so-called *disconnectome*, which only includes all streamlines that pass through a WMH. the native space of this file is the ACPC space by QSIprep. |
| | *_desc-schaefer[100,200,400]x7_desc-WMH_connectome.csv | The disconnectome. Available for different resolutions of the Schaefer atlas (100, 200, 400 regions). |
| | *_desc-schaefer[100,200,400]x7_desc-WMH_assignments.csv | The assignments of the disconnectome. Available for different resolutions of the Schaefer atlas (100, 200, 400 regions). |
| | *_desc-schaefer[100,200,400]x7_desc-WMH_desc-sift_connectome.csv | Spherical-deconvolution Informed Filtering of Tractograms of the disconnectome. Available for different resolutions of the Schaefer atlas (100, 200, 400 regions). |
| | *_desc-schaefer100x7_desc-WMH_desc-sift_assignments.csv | SIFT assignments of the disconnectome. Available for different resolutions of the Schaefer atlas (100, 200, 400 regions). |
| | *_desc-preproc_desc-desc-[ALGORITHM]filled_T1w.nii.gz | Preprocessed T1 after Lesion Filling. Lesion Filling corrects the intensities which might be distorted due to WMH. |
| **wmh/*/anat/** | *_from-T1acpc_to-MNI_Composite.h5 | ANTs warp field from the T1acpc space (as used in qsiprep) to MNI. Useful to register QSIprep output into MNI space. |
| | *_from-T1acpc_to-MNI_InverseComposite.h5 | ANTS warp field from MNI space to the T1acpc space (as used in qsiprep). |
| | *_space-MNI_desc-acpc_desc-preproc_T1w.nii.gz | The in qsiprep used T1 registered into MNI space. |
| **wmh/derivatives/** | *_peri_wmhvolume.csv & *_deep_wmhvolume.csv | Read out WMH volume for the WMH in the periventricular and deep white matter. Separate files for each subject. |

# Additional Analysis not included in the pipeline
## Registration of WMH masks to MNI space using an intermediate template (RegLSM)

For the purpose of lesion-symptom mapping and to achieve the highes precision for anatomical mapping, we performed registration of WMH masks to MNI using RegLSM. (https://github.com/Meta-VCI-Map/RegLSM). RegLSM is an image registration tool provided specifically for the purpose of lesion symptom mapping. Registration was performed using an intermediate MNI template generated from healthy, elderly control group. By this, we adressed the bias of the standard MNI template that is based on healthy individuals of youger age. 

Since RegLSM is currently only supported for Windows systems, this method can sadly be not implemented on the HPC. 

Still, the output has been exported onto the cluster: in the folder projects/CSI_HCHS/data/wmh/*/*/*/LOCATE/, the file *_space-MNI_desc-RegLSM_desc-masked_desc-wmh_desc-LOCATE_mask.nii is the final WMH mask in MNI registered with RegLSM. As input, we used FLAIR and T1 weighted images. Before registration to MNI, all images are registered to a template created from a cohort of advanced age (mean age 73, N = 50, see the paper doi:10.1016/j.neuroimage.2012.03.020). This has the advantage that the registration will be more precise, since the template has similar characteristics to the HCHS cohort (enlarged ventricles etc.) compared to the standard MNI template, which is based on healthy young participants. The template we used was "sct1_unsmooth".

# Addressing dataset idiosyncrasies
## Calculation on HPC
This script works with data from the AWS client. Since the aws-client cannot deal with more than one download at the same time, we have to run the script sequentially and not in parallel. This also means that we cannot run all subjects at the same time (because that would take more than maximum time limit of 2 days) but have to start them in blocks. Therefore, this script needs a list of subjects as input. You can start the script by running "01_pipelines_submission.sh $(cat $SUBJECTLIST)". You can automatically generate lists of 100 subjects from all subjects by running 01_pipelines_submission.sh with the command "04_postproc_define_subs". This command takes all subjects and creates lists with 100 subjects. If you want to change the number of subjects per list, just change the SUBJS_PER_NODE in the 01_pipelines_submission.sh in both the "04_postproc_define_subs" step AND in the "04_postproc" step.
