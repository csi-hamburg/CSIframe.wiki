Preprocessing of resting state fMRI data leverages [fMRIprep](https://fmriprep.org/en/stable/index.html) which unites best practices of functional MRI processing in a preconfigured pipeline.

## Pipeline description
### Anatomical preprocessing
* N4 bias field correction
* Skull stripping
* Spatial normalization to MNI
* Tissue segmentation of CSF, WM and GM
* Surface preprocessing (FreeSurfer)
* Brain mask refinement
### BOLD preprocessing
* Reference image estimation (if "sbref" not available) 
* Skull strip BOLD
* Head-motion estimation (`mcflirt`, using reference)
* Slice time correction (AFNI's `3dTShift`)
* Susceptibility distortion correction
* EPI to T1w registration
* Spatial normalization to standard spaces
* EPI to FreeSurfer surfaces
* CIFTI-output creation (`fsaverage`, HCP's `fsLR`)
* Confounds estimation
* ICA-AROMA denoising

## Applied command
```
   singularity run --cleanenv --userns -B $PROJ_DIR -B $TMP_DIR:/tmp -B $TMP_IN:/tmp_in -B $TMP_OUT:/tmp_out \
   $ENV_DIR/fmriprep-21.0.0rc1 \
   /tmp_in /tmp_out participant \
   -w /tmp \
   --participant-label $1 \
   --output-spaces $OUTPUT_SPACES \
   --nthreads $SLURM_CPUS_PER_TASK \
   --omp-nthreads $OMP_NTHREADS \
   --mem-mb $MEM_MB \
   --stop-on-first-crash \
   --ignore t2w \
   --fs-subjects-dir /tmp_out/freesurfer \
   --use-aroma \
   --cifti-output 91k \
   --random-seed 12345 \
   --use-syn-sdc \
   --force-syn \
   --notrack \
   --skip_bids_validation \
   --fs-license-file envs/freesurfer_license.txt
```

## Addressing dataset idiosyncrasies
We recommend to fit the pipeline to the individual dataset in terms of susceptibility distortion correction (SDC). 
### Fieldmap acquisition
If Fieldmap has been acquired fieldmap-based SDC plus SyN-SDC is performed.
### Fieldmap-less acquisition
In case of a fieldmap-less acquisition only SyN SDC is used by providing the flags `--use-syn-sdc` and `--force-syn`

## Outputs
Taken from [fmriprep documentation](https://fmriprep.org/en/stable/outputs.html).

### anat
    *T1w_brainmask.nii.gz - Brain mask derived using ANTs’ antsBrainExtraction.sh.
    *T1w_class-CSF_probtissue.nii.gz
    *T1w_class-GM_probtissue.nii.gz
    *T1w_class-WM_probtissue.nii.gz tissue-probability maps.
    *T1w_dtissue.nii.gz Tissue class map derived using FAST.
    *T1w_preproc.nii.gz Bias field corrected T1w file, using ANTS’ N4BiasFieldCorrection
    *T1w_space-MNI152NLin2009cAsym_brainmask.nii.gz Same as _brainmask above, but in MNI space.
    *T1w_space-MNI152NLin2009cAsym_class-CSF_probtissue.nii.gz
    *T1w_space-MNI152NLin2009cAsym_class-GM_probtissue.nii.gz
    *T1w_space-MNI152NLin2009cAsym_class-WM_probtissue.nii.gz Probability tissue maps, transformed into MNI space
    *T1w_space-MNI152NLin2009cAsym_dtissue.nii.gz Same as _dtissue above, but in MNI space
    *T1w_space-MNI152NLin2009cAsym_preproc.nii.gz Same as _preproc above, but in MNI space
    *_from-MNI152NLin2009cAsym_to-T1w_mode-image_xfm.h5 Composite (warp and affine) transform to map from MNI to T1 space
    *_from-T1w_to-MNI152NLin2009cAsym_mode-image_xfm.h5 Composite (warp and affine) transform to transform T1w into MNI space

### freesurfer
    fsaverage/
    fs_subject_directory/ (with mri/, surf/, stats/, ...)

### func

    Preprocessed BOLD for each output space (defaults to T1w MNI152NLin2009cAsym)
    *_boldref.nii.gz 
    *_desc-brain_mask.nii.gz
    *_desc-preproc_bold.nii.gz 
    *_desc-smoothAROMAnonaggr_bold.nii.gz

    FreeSurfer segmentations in T1w space
    *_space-T1w_desc-aparcaseg_dseg.nii.gz 
    *_space-T1w_desc-aseg_dseg.nii.gz

    CIFTI and Grayordinate files (CIFTI = container for both volumetric data for subcortical and surface data for cortical timeseries)
    *_space-<space_label>_hemi-[LR]_bold.func.gii
    *_bold.dtseries.nii
    
    Extracted confounding time series
    *_desc-confounds_timeseries.tsv
    *_desc-confounds_timeseries.json

