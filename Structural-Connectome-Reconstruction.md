# Structural Connectome Reconstruction

Reconstruction of structural connectomes is based on QSIprep's QSIrecon workflows which operate on a DWI preprocessed by previous QSIprep routines.

Based on the diffusion imaging acquisition scheme two reconstruction workflows are used / recommended. 

## Single-shell data
In case of single-shell DWI data `mrtrix_singleshell_ss3t` is used which comprises response function estimation, derivation of fibre orientation distributions via single-shell three tissue constrained spherical deconvolution (SS3T-CSD) leveraging MRtrix3Tissue (https://3Tissue.github.io). FODs are subsequently normalized. Next, anatomically constrained tractography is performed utilising probabilistic tractography (iFOD2). Resulting tractograms are weighted by spherical deconvolution informed filtering of tractograms (SIFT2). By that weighted streamline counts become biologically more plausible measure due to them being related to FOD amplitudes which approximate the intraaxonal volume of underlying fibre bundles. Finally, structural connectomes are reconstructed by defining edges as sampling tractograms in accordance with multiple atlas parcellations: 

        schaefer100x7, schaefer100x17, schaefer200x7, schaefer200x17, schaefer400x7, schaefer400x17: [Schaefer2017], [Yeo2011]

        brainnetome246: [Fan2016]

        aicha384: [Joliot2015]

        gordon333: [Gordon2014]

        aal116: [TzourioMazoyer2002]

        power264: [Power2011]

### Command example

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
   --recon_input data/qsiprep/$1 --recon_spec mrtrix_singleshell_ss3t"
```


## Multi-shell data
In case of multi-shell data `mrtrix_multishell_msmt` is used. Except for using multi-shell multi-tissue CSD (MSMT-CSD) instead of SS3T-CSD the same pipeline as above is executed.

### Command example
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
   --recon_input data/qsiprep/$1 --recon_spec mrtrix_multishell_msmt"
```



 