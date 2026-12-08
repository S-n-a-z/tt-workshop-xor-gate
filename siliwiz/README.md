# NMOS layout and simulation

The layouts use the p-type substrate and body-tap arrangement of the [workshop starter](https://app.siliwiz.com/?preset=nmosfet_start). The added n-diffusion and crossing polysilicon form the NMOS. Metal1 and vias connect the gate to `in`, the drain to `vdd` and the source to `vss`. A p-tap connects the body to `vss`.

1. Open [SiliWiz](https://app.siliwiz.com/), choose **Load**, and select one of the layouts below. Check **Cross Section & DRC** and move the cut line across the middle of the diffusion, through the source and drain contacts.
2. Select **Simulation**. The blue trace shows the 0–5 V gate ramp over 50 µs. With the source and body at 0 V, the blue trace is also VGS. The orange trace is the drain current in milliamps, plotted as `-1000 × i(vdd)`. The drain supply is held at 5 V.
3. Load the second layout and compare the plateau after 50 µs. The shorter channel conducts more current at the same gate drive.

| Layout | Extracted W | Extracted L | Drain current at VGS = 5 V | SiliWiz DRC |
|---|---:|---:|---:|---|
| [Baseline](nmos.json) | 9.72 µm | 2.34 µm | ≈4.6 mA | Pass |
| [Longer gate](nmos-long-gate.json) | 9.72 µm | 3.60 µm | ≈3.0 mA | Pass |

The current starts rising near 1 V. The extracted simulator model uses a threshold parameter of 1 V. Dimensions come from the extracted SPICE netlists and currents come from the plotted traces. The numbers apply to the SiliWiz teaching model.
