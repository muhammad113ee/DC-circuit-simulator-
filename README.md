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

[Hand calculations]
## Hand calculations

### 1. Series-parallel
12 V → 1 kΩ → (1 kΩ ∥ 1 kΩ)

$$R_p=\frac{1\times1}{1+1}=0.5\text{ k}\Omega,\quad R_T=1+0.5=1.5\text{ k}\Omega$$

$$I=\frac{12}{1.5}=8\text{ mA},\quad V_p=8\times0.5=4\text{ V}$$

$$I_{branch}=\frac{4}{1}=4\text{ mA}$$

### 2. Two sources
10 V –1 kΩ– A –1 kΩ– 15 V, and 1 kΩ from A to ground

$$\frac{10-A}{1}+\frac{15-A}{1}=\frac{A}{1}$$

$$A=\frac{25}{3}=8.33\text{ V}$$

$$I_1=10-\frac{25}{3}=1.67\text{ mA},\quad I_2=15-\frac{25}{3}=6.67\text{ mA}$$

### 3. Bridge
12 V; left side 1 kΩ (top), 2 kΩ (bottom); right side 2 kΩ (top), 1 kΩ (bottom); 1 kΩ between middle nodes X and Y

Node X:

$$\frac{12-X}{1}=\frac{X}{2}+\frac{X-Y}{1}\Rightarrow 5X-2Y=24$$

Node Y:

$$\frac{12-Y}{2}+\frac{X-Y}{1}=\frac{Y}{1}\Rightarrow -2X+5Y=12$$

$$X=\frac{48}{7}=6.86\text{ V},\quad Y=\frac{36}{7}=5.14\text{ V}$$

$$I_{across}=\frac{X-Y}{1}=\frac{12}{7}=1.71\text{ mA}$$

$$I_{total}=\frac{12-X}{1}+\frac{12-Y}{2}=\frac{60}{7}=8.57\text{ mA}$$
