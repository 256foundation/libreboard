# Libreboard Rev 3 model sources

KiCad resolves these files from `${KIPRJMOD}/libreboard.3dshapes`. Keep the folder beside the PCB. The table covers the additions for Rev 3 and the models reconnected from this repository.

| Position | STEP file | Source |
|---|---|---|
| J52, J54 | `0470531000.stp` | Already in project |
| J100, J101 | `7790.step` | Already in project |
| FB1 | `BLM15PX221SN1D.step` | Already in project |
| BT1 | `BatteryHolder_Keystone_3000_1x12mm.step` | [KiCad 10 models](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/master/Battery.3dshapes) |
| U17 | `DB0016A.stp` | Already in project |
| Y1 | `Oscillator_SMD_SeikoEpson_SG210-4Pin_2.5x2.0mm.step` | [KiCad 10 models](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/master/Oscillator.3dshapes) |
| U10 | `QFN-16-1EP_4x4mm_P0.65mm_EP2.1x2.1mm.step` | [KiCad 10 models](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/master/Package_DFN_QFN.3dshapes) |
| U4, U14 | `RYQ0021A.stp` | Already in project |
| U9 | `SK6812SIDE-A-RVS_C2890037.step` | [EasyEDA C2890037](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/67027208803a44bf8ed89d1ce8acb277) |
| M2, M3, M4, M5 | `SMTSO2015CTJ_C2916320.step` | [EasyEDA C2916320](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/8a23edcb4d9f42779f68dd126de79d91) |
| U20 | `SOT-223-5_C130904.step` | [EasyEDA C130904](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/567ed83baaf842ecbdb466b400c7c1b8) |
| L2, L3 | `SRN8040-4R7Y_C6685196.step` | [EasyEDA C6685196](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/390c7283b40d4c97b113efc310dba998) |
| L1 | `SRP5030CC.stp` | Already in project |
| U11 | `TQFP-64-1EP_10x10mm_P0.5mm_EP8x8mm.step` | [KiCad 10 models](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/master/Package_QFP.3dshapes) |
| J15 | `USB-C_1054500101_C134092.step` | [EasyEDA C134092](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/753ec1c05a40429c836855bddae44cbc) |
| U21 | `WQFN-30_RNH_C165155.step` | [EasyEDA C165155](https://modules.easyeda.com/qAxj6KHrDKw4blvCG8QJPs7Y/db8cca3278554dd79dd0e7b7f825ecec) |

The M.2 nuts are additional models on J4. FB1 uses a same-size Murata bead, J15 uses a library USB-C shell, and U10, U11 and Y1 use package or family models. Use the part drawings for mechanical clearance.

The project-local footprint library mirrors the board links for its ten affected definitions. The seven positions using system footprints (L2, L3, U10, U11, U20, U21 and Y1) have board-specific 3D assignments. Preserve those assignments when refreshing footprints from system libraries.

KiCad library models are provided by the [KiCad library contributors](https://www.kicad.org/libraries/license/). EasyEDA links identify the source model for the corresponding LCSC order code. Confirm permission before redistributing third-party models.
