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
*_atlas.mif.gz each atlas volume saved as .mif.gz 
*_atlas.nii.gz each atlas volume saved as .nii.gz
*_mrtrixLUT.txt each atlas mrtrix look up table
*_origLUT.txt each atlas original look up table
*csfFODmtnormed_ss3tcsd.mif.gz normalized csfFODs
*csfFOD_ss3tcsd.txt csfFODs
*gmFODmtnormed_ss3tcsd.mif.gz normalized gmFODs
*gmFOD_ss3tcsd.txt gmFODs
*mtinliermask_ss3tcsd.nii.gz
*mtnorm_ss3tcsd.nii.gz
*siftweights_ifod2.csv SIFT2 weights
*wmFODmtnormed_ss3tcsd.mif.gz normalized wmFODs
*wmFOD_ss3tcsd.txt wmFODs
*dhollanderconnectome.mat mat-file with connectomes of all atlases
```


 