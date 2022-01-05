# Pipeline description
This pipeline contains the preprocessing of the anatomical images for the WMH segmentation, the WMH segmentation (with choosing which algorithm to run) and the evaluation of the segmentations (if necessary - you need manual masks for this). Moreover, it contains a post-processing script which serves additional output after the segmentation itself.

The pipeline for the WMH segmentation contains several steps. It is important to know, that some scripts require the output of other scripts. Therefore, scripts are named numerically when they have a dependence. The scripts are the following:
- wmh_01_prep
- wmh_02_segment
- wmh_03_combine
- wmh_04_postproc
- wmh_threshold_finder_01
- wmh_threshold_finder_02

# Applied commands



# Output