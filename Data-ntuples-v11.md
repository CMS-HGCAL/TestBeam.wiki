Dear all, 

a new version of ntuples for the reconstructed beam test data taken in June 2018 are available here:
/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/ntuples/v11

The content of the documenting README_v11.txt therein is:

# Version 11: produced 25th August 2018
- general idea and content of the ntuples described in the slides from the HGC system test meeting on 04th July 2018:
https://indico.cern.ch/event/741648/contributions/3063289/attachments/1680752/2700516/Reco_ntuples_04July2018.pdf

## Software:
- https://github.com/CMS-HGCAL/TestBeam.git, branch CERN_TestBeam_2018_Ipbus_ntuples
- (CMSSW_9_3_0)
- repository revision: c71ba3a8d8ed6513f5ec604c34cd3801d860415b


Two changes with respect to the previous version:

1. updated electronic map:
        - 23 inner calibration pads were connected to the ASIC and are now included in the electronic map hence for the reconstruction and further analysis
2. adc calibration:
        - updated HG to LG calibration values taken from the file provided by Chia-Hung /afs/cern.ch/user/c/chchien/public/2018_June_HGLG/HGLG_sat_Spline_100GeV.root (date of access: 20 August 2018)
        - HG/LG calibration factors are provided and applied per-channel
        - possible offsets between HG-LG are not included

### Conditions
* electronic map: `HGCal/CondObjects/data/map_CERN_Hexaboard_June_28Sensors_28EELayers_V1.txt`
* layout file: `HGCal/CondObjects/data/layerGeom_june2018_h2_28layers.txt`
* adc calibration file: `HGCal/CondObjects/data/hgcal_calibration_June2018_v2.txt`
* layer positioning (for dwc extrapolation): `HGCal/CondObjects/data/layer_distances_CERN_Hexaboard_June2018_28Layers_v2.txt`


### dependencies:
- "unpacked_raw": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/unpacked`
- "unpacked_ROOT": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/skiroc2cms/v2`
- "timing": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/ORM_timingFiles`
- "pedestals": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/pedestals/v3`
- "rawhits": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/rawhits/v3`
- "rechits": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/rechits/v6`
- "dwc_raw": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/dwc`
- "dwc_reconstructed": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/dwc/v3`
- "merged_CMSSW": `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/mergedReco/v11`

Let me know in case you have any questions.

@tquast


P.S. Earlier versions of the ntuples and changelogs w.r.t. to previous versions may also be found in the parent folder:  `/eos/cms/store/group/dpg_hgcal/tb_hgcal/2018/cern_h2_june/offline_analysis/ntuples/`
