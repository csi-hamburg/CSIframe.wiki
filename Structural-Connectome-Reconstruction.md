Reconstruction of structural connectomes is based on [QSIprep](https://qsiprep.readthedocs.io/en/latest/index.html)'s [QSIrecon](https://qsiprep.readthedocs.io/en/latest/reconstruction.html) workflows which operate on a DWI preprocessed by previous QSIprep routines.



## Pipeline description
* Response function estimation
* Fiber orientation distribution (FOD) reconstruction with constrained spherical deconvolution (CSD)
* FOD normalization
* Anatomically-constrained probabilistic tractography (iFOD2)
* Spherical-deconvolution-informed filtering of tractogram (SIFT2)
* Connectome reconstruction with multiple atlases (schaefer, brainnetome, aicha, gordon, aal, power)

## Applied command

To have QSIprep perform a QSIrecon workflow directly upon preprocessing the flags `--recon_input <path to qsiprep output>` and `--recon-spec <reconstruction workflow name>` have to be added to the command call.

```
singularity run --cleanenv --userns -B $PROJ_DIR -B $TMP_DIR/:/tmp \
   $ENV_DIR/qsiprep-0.14.2 \
   data/raw_bids data participant \
   -w /tmp \
   --participant-label $1 \
   --nthreads $SLURM_CPUS_PER_TASK \
   --skip-bids-validation \
   --bids-database-dir data/raw_bids/code/pybids_db \
   --use-syn-sdc \
   --force-syn \
   --output-space T1w \
   --nthreads $SLURM_CPUS_PER_TASK \
   --omp-nthreads $OMP_NTHREADS \
   --mem_mb $MEM_MB \
   --denoise-method dwidenoise \
   --unringing-method mrdegibbs \
   --skull-strip-template OASIS \
   --stop-on-first-crash \
   --output-resolution $OUTPUT_RESOLUTION \
   --fs-license-file envs/freesurfer_license.txt \
   --recon_input data/qsiprep/$1 --recon_spec $RECON_PIPELINE"
```

## Address dataset idiosyncrasies
Based on the diffusion imaging acquisition scheme two reconstruction workflows are used / recommended. 
### Single-shell data
In case of single-shell DWI data `mrtrix_singleshell_ss3t` which derives fibre orientation distributions via single-shell three tissue constrained spherical deconvolution (SS3T-CSD) leveraging [MRTrix3Tissue](https://3Tissue.github.io). (`--recon-spec mrtrix_multishell_msmt`)
### Multi-shell data
In case of multi-shell data multi-shell multi-tissue constrained spherical deconvolution is applied. (`--recon-spec mrtrix_multishell_msmt`)

## Outputs

```
*space-T1w_desc-preproc_space-T1w_desc-aal116_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-aal116_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-aal116_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-aal116_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-aicha384_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-aicha384_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-aicha384_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-aicha384_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-brainnetome246_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-brainnetome246_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-brainnetome246_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-brainnetome246_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-csfFODmtnormed_ss3tcsd.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-csfFOD_ss3tcsd.txt
*space-T1w_desc-preproc_space-T1w_desc-gmFODmtnormed_ss3tcsd.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-gmFOD_ss3tcsd.txt
*space-T1w_desc-preproc_space-T1w_desc-gordon333_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-gordon333_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-gordon333_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-gordon333_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-mtinliermask_ss3tcsd.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-mtnorm_ss3tcsd.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-power264_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-power264_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-power264_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-power264_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x17_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x17_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x17_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x17_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x7_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x7_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x7_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer100x7_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x17_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x17_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x17_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x17_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x7_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x7_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x7_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer200x7_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x17_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x17_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x17_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x17_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x7_atlas.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x7_atlas.nii.gz
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x7_mrtrixLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-schaefer400x7_origLUT.txt
*space-T1w_desc-preproc_space-T1w_desc-siftweights_ifod2.csv
*space-T1w_desc-preproc_space-T1w_desc-wmFODmtnormed_ss3tcsd.mif.gz
*space-T1w_desc-preproc_space-T1w_desc-wmFOD_ss3tcsd.txt
*space-T1w_desc-preproc_space-T1w_dhollanderconnectome.mat
```


 