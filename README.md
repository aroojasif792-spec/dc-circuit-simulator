# DC Circuit Simulator

A simple web app to build and solve DC circuits.

## Features
- Place a DC voltage source, resistors, wires and a ground on a grid
- Set the value of each part
- Press Run to get every node voltage and branch current
- Uses nodal analysis, with ground as the 0 V reference
- Shows clear error messages (for example, no ground)

## How to use
1. Open index.html in your browser.
2. Choose a part and click a grid segment to place it.
3. Choose Ground and click a grid point.
4. Press Run to see the results.

## Example
10 V source with 1 kΩ and 2 kΩ in series: current is 3.33 mA, node voltages are 10 V and 6.67 V.

## Built with
HTML, CSS and JavaScript. No libraries. The code was written with AI help, and the prompts are in PROMPTS.md.
