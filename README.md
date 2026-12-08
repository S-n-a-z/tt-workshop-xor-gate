# Tiny Tapeout Workshop XOR Gate

London Tiny Tapeout TA workshop project. The circuit lights the top segment of the Wokwi display when exactly one of two input switches is on.

## 1. Draw and simulate an NMOS

The baseline and longer-gate layouts both passed SiliWiz DRC. With the gate and drain at 5 V, the baseline produced about 4.6 mA and the longer-gate device about 3.0 mA. The layout files, extraction dimensions and simulation instructions are in [SiliWiz results](siliwiz/README.md).

## 2. Wire and simulate a logic gate

DIP switches 1 and 2 drive inputs A and B. The XOR output Y drives segment A through output 0. All four input combinations were checked in Wokwi with no electrical-rule warnings. See the [Wokwi simulation](https://wokwi.com/projects/482861737615344641), [schematic source](wokwi/diagram.json) and [pin mapping and truth table](docs/info.md).

## 3. Build the chip layout

The Tiny Tapeout Wokwi submission wizard generated this repository for GF 26g. The project metadata and pin labels are in [info.yaml](info.yaml). GitHub Actions fetches the saved Wokwi design, generates the GDS layout and runs Tiny Tapeout's precheck. The GDS workflow contains the layout viewer and build artefacts. See the [GDS and precheck runs](https://github.com/S-n-a-z/tt-workshop-xor-gate/actions/workflows/gds.yaml).
