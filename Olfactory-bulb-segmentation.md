Olfactory bulb volumetry harnessing [olfsegnet](https://github.com/Deep-MI/olf-bulb-segmentation) based on high-resolution T2w.


## Pipeline description
* Resampling
* Olfactory bulb segmentation

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
### Containers
* olfsegnet_cpu


## Code

https://github.com/csi-hamburg/CSIframe/blob/main/pipelines/obseg/obseg.sh


## Outputs

```
| Name | Content |
| - | - | 
| **obseg/*/mri** | |
| loc_heatmap.nii.gz | |
| loc_orig.nii.gz| |
| ob_seg.nii.gz | Olfactory bulb segmentation mask |
| orig.nii.gz | Input image |
| - | - |
| **obseg/*/QC** | |
| coronal_screenshot.png | coronal QC image |
| overall_screenshot.png | multiple perspective QC image |
| - | - |
| **obseg/*/stats** | |
| localization_stats.csv | |
| segmentation_stats.csv | Summary measures (like OB volume) as csv |