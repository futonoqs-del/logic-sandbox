# Logic Box

[简体中文](README.md)

A single-file digital circuit sandbox for dragging components, wiring them up, and watching signals flow in real time in the browser.

No dependencies, no build step, and no internet connection required—just open `logic-sandbox.html` and start building.

## Features

- **11 Components**: Switch, Clock, AND, OR, NOT, XOR, NAND, NOR, D Flip-Flop, LED, and 7-Segment Display.
- **Real-time Evaluation**: Multiple iterations per frame allow feedback loops (e.g., S-R latches, ring oscillators) to run without freezing.
- **Subcircuit Packaging**: Group selected components into a single block for reuse, and unpack them back when needed.
- **Built-in Examples**: Blinking LED, Half Adder, S-R Latch, and 4-bit Counter.
- **Auto-save**: Circuits (including subcircuit definitions) are saved in browser local storage and restored on the next visit.
- **Touch Support**: Pinch-to-zoom/pan, multi-select, delete, and one-tap duplicate.

## Getting Started

1. Download or clone this repository.
2. Open `logic-sandbox.html` directly in your browser.

## Controls

| Action | How to |
| --- | --- |
| Place component | Click a component button at the top, then click on the canvas (hold `Shift` to place continuously) |
| Move component | Drag the component directly |
| Wire | Drag from an output dot (right) to an input dot (left). Available inputs highlight while dragging and snap on release |
| Toggle switch | Click the switch component |
| Select | Click an element; `Shift` + drag to box-select; or enable "Multi-select" to tap elements one by one |
| Disconnect wire | Select the wire and press `Delete`, double-click it, or right-click it |
| Delete | Select and press `Delete`, or click "Delete" on the toolbar |
| Copy / Paste | `Ctrl+C` / `Ctrl+V`, or click "Copy" on the toolbar |
| Pack / Unpack | `Ctrl+G` / `Ctrl+Shift+G`, or use the toolbar buttons |
| Pan / Zoom | Drag on blank space to pan, scroll wheel to zoom; pinch to zoom/pan on touch devices |
| Highlight connections | Hover over a component for ~0.4s to highlight its directly connected wires |

## Built-in Examples

| Example | Description |
| --- | --- |
| **Blinking LED** | A clock connected to an LED; a basic sequential demo |
| **Half Adder** | XOR gate for the sum, AND gate for the carry |
| **S-R Latch** | Two cross-coupled NOR gates demonstrating feedback loop evaluation |
| **4-bit Counter** | D flip-flops + NOT gates forming T flip-flops, driving a 7-segment display |

## Technical Notes

- **Size**: Single HTML file, ~47 KB.
- **Stack**: Vanilla HTML, CSS, and JavaScript. No frameworks, build steps, or third-party dependencies.
- **Rendering & Input**: Rendered with SVG; interactions handled via Pointer Events.
- **Evaluation**: Fixed 10 iterations per frame (clear inputs → propagate wires → compute outputs); 4 internal iterations for subcircuits.
- **Persistence**: `localStorage` with the entire circuit (including subcircuit definitions) serialized as JSON.

## Known Limitations

- Subcircuits cannot be nested.
- Subcircuits are reused via copy/paste; there is no dedicated component library panel.
- Works on mobile, though dragging wires is less convenient than on desktop.
