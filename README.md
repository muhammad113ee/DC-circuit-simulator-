🌐 Open DC Circuit Simulator
https://muhammad113ee.github.io/DC-circuit-simulator-/
# DC Circuit Simulator (Nodal Lab)

**Live demo:** https://muhammad113ee.github.io/DC-circuit-simulator-/

A browser-based circuit simulator that solves circuits using
modified nodal analysis.

## Features
- DC and AC sources, resistors, capacitors, inductors
- Wires, switches, ground
- Multimeter and Thévenin/Norton tool
- 2D and 3D views
- Conventional and electron current flow

## How to use
1. Pick a part and place it on the grid.
2. Set its value.
3. Add a ground.
4. Press Run.

## Verification
| Circuit | Hand calculation and simulator result |
|---|---|
| Series-parallel | 8 mA total, 4 mA per branch, 4 V |
| Two sources | A = 8.33 V, 1.67 mA, 6.67 mA |
| Bridge | 6.86 V, 5.14 V, 1.71 mA across, 8.57 mA total |

A negative sign shows current direction only.

[Hand calculations](Circuit_hand_calculations.pdf)
