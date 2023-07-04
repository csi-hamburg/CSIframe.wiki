# Pipeline description
This pipeline contains the summary of the PVS quantification metrics. The script is the same for both the frangi and the rorpo filter. 

## Pipeline specific dependencies
### Pipelines which need to be run first
* [Functional-MRI-processing](https://github.com/csi-hamburg/CSIframe/wiki/Functional-MRI-Preprocessing)
* [WMH Segmentation](https://github.com/csi-hamburg/CSIframe/wiki/WMH-Segmentation-2)
* [PVS Segmentation: Postprocessing](https://github.com/csi-hamburg/CSIframe/wiki/PVS-Segmentation:-Postprocessing)

### Containers
* none

## Code
- https://github.com/csi-hamburg/CSIframe/tree/main/pipelines/pvs_frangi/pvs_frangi_summary.sh
- https://github.com/csi-hamburg/CSIframe/tree/main/pipelines/pvs_rorpo/pvs_rorpo_summary.sh

## Inputs
| Folder | Name | Content |
| - |  - | - |
| **pvs_frangi/derivatives** | | |
| | *_pvsvolume.csv | PVS volume |
| | *_pvscount.csv | PVS count |

## Outputs
| Folder | Name | Content |
| - | - | - |
| **pvs_frangi/derivatives** | | |
| | *_summary.csv | Contains PVS volume and count of all participants |

# Addressing dataset idiosyncrasies
