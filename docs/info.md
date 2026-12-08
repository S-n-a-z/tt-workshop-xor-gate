## How it works

The circuit implements a two-input XOR gate. Inputs A and B connect to `ui_in[0]` and `ui_in[1]`. Output Y is high when exactly one input is high and appears on `uo_out[0]`. The logic is combinational. It has no clock or reset requirement.

## How to test

In Wokwi, use DIP switches 1 and 2. The top segment of the display is driven by Y. On the Tiny Tapeout demo board, drive inputs 0 and 1 and observe output 0.

| A | B | Expected Y | Top segment |
|---|---|---|---|
| 0 | 0 | 0 | Off |
| 0 | 1 | 1 | On |
| 1 | 0 | 1 | On |
| 1 | 1 | 0 | Off |

## External hardware

No external hardware is required to simulate the circuit in Wokwi. Use the Tiny Tapeout demo board or equivalent digital I/O to test a manufactured design.
