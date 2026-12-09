# ONU DRAM Logical Simulator

Interactive single-page visualizer that simulates an ONU's DRAM at the logical level (Address Bus, Data Bus D7–D0 and an 8×8 cell array) and shows how each `memtester` test pattern exercises it.

## Features

- 18 memtester test patterns (Stuck Address, Random Value, Compare XOR/SUB/MUL/DIV/OR/AND, Sequential Increment, Solid Bits, Block Sequential, Checkerboard, Bit Spread, Bit Flip, Walking Ones/Zeroes, 8-bit / 16-bit Writes)
- Fault injection: stuck bit, address aliasing, crosstalk, data-bus short (D2–D3)
- WRITE → VERIFY cycle with live telemetry, verify log and cell inspector
- Playback controls (play/pause, step, reset, speed) and light/dark theme

## Run

Open `index.html` in a browser. No build step; Tailwind CSS and fonts load from CDN.

---

Futureverse Research Lab. under Broadband Access Network Engineering Department
