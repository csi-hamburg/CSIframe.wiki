Morphometric analysis based on T1w employing the [Computational Anatomy Toolbox](http://www.neuro.uni-jena.de/cat12-html/cat.html).

## Pipeline description
* Voxel-based processing for voxel-based and deformation-based morphometry
* Surface-based processing for surface-based morphometry
* ROI-based processing for region-based morphometry

## Pipeline specific dependencies
### Pipelines which need to be run first
* [bidsify](https://github.com/csi-hamburg/CSIframe/wiki/Bidsification)
### Containers
* cat12_standalone
* mrtrix3

## Code
https://github.com/csi-hamburg/hummel_processing/blob/main/pipelines/cat12/cat12.sh

## Outputs
Based on [CAT12 documentation](http://www.neuro.uni-jena.de/cat12/CAT12-Manual.pdf) p. 61-62.

| Name | Content |
| - | - | 
| cat12/*/mri/ | |
| mwp1T1.nii   | Modulated, warped (normalized), partial volume segmentation, gray matter |
| mwp2T1.nii   | Modulated, warped (normalized), partial volume segmentation, white matter |
| p0T1.nii   | partial volume label |
| smwp1T1.nii | Smoothed 6mm, modulated, warped (normalized), partial volume segmentation, gray matter |
| wj_T1.nii | |
| wmT1.nii | warped, modulated, T1w |

| cat12/surf/ | |
| *.central.T1.gii | Left/right hemisphere coordinates and faces of the central surface |
| *.pbt.T1 | Left/right hemisphere distance measure for internal mapping |
| *.sphere.reg.T1.gii | Left/right hemisphere coordinates and faces of the sphere after spherical registration |
| *.sphere.T1.gii | Left/right hemisphere coordinates and faces of the spherical projection of the central surface |
| *.thickness.T1 | Left/right hemisphere thickness values of the surface |
| s12.mesh.thickness.resampled_32k.T1.dat | Thickness of surfaces in fsLR/HCP/32k space |
| s12.mesh.thickness.resampled_32k.T1.gii | Thickness of surfaces in fsLR/HCP/32k space |
| s12.mesh.thickness.resampled.T1.dat | Thickness of surfaces in fsaverage/FreeSurfer/164k space |
| s12.mesh.thickness.resampled.T1.gii | Thickness of surfaces in fsaverage/FreeSurfer/164k space |

 
| rh.sphere.reg.T1.gii
rh.pial.T1.gii     rh.white.T1.gii        | atlas in input BOLD space |
rh.pbt.T1          rh.thickness.T1       
rh.central.T1.gii  rh.sphere.T1.gii     




