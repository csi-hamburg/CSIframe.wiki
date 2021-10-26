Reconstruction of functional connectomes from rsfMRI data is achieved by utilising the `fc` module of [xcpEngine](https://xcpengine.readthedocs.io/).

## Pipeline description
The functional stream of xcpEngine operates on fMRIprep outputs (we supply the BOLD image processed with AROMA `*-smoothAROMAnonaggr_bold.nii.gz`) to perform further denoising before functional connectome reconstruction. We decided for `36p+spkreg` as the denoising strategy as it provides together with AROMA [superior performance in noise correction](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5483393/).

### Functional connectome reconstruction
* 36 parameter confound regression
* Spike regression
* Functional connectome reconstruction

## Applied command
```
   singularity run --cleanenv --userns -B $PROJ_DIR/data:/data -B $TMP_DIR/:/tmp \
   $ENV_DIR/$XCPENGINE_VERSION \
   -d code/pipelines/xcpengine/$design \
   -c /tmp/${1}_ses-${SESSION}_cohort_file.txt \
   -i /tmp \
   -r /data \
   -o $OUT_DIR \
   -t 1
```

## Outputs
Taken from [xcpengine documentation](https://fmriprep.org/en/stable/outputs.html).

### func

    *_network.txt # correlation matrix in vector form
    *.net # Pajek adjacency
    *_ts.1D # Nodal time series
    *.nii.gz # atlas in input BOLD signal space


