# Day 2: Timing Libraries, Hierarchical vs. Flat Synthesis, and Flop Coding Styles

This folder documents the Day 2 labs of the **SKY130 RTL Design and Synthesis Workshop**, covering `.lib` timing libraries, hierarchical vs. flat synthesis, D-flip-flop coding styles, and synthesis optimizations.

---

## 🛠️ Tools & Technology Used
* **Simulator:** `iverilog` & `vvp`
* **Waveform Viewer:** `gtkwave`
* **Synthesis Tool:** `yosys`
* **Standard Cell Library:** `sky130_fd_sc_hd__tt_025C_1v80.lib`

---

## 📂 Lab 1: Hierarchical vs. Flat Synthesis (`multiple_modules.v`)
Explored how Yosys preserves module hierarchy by default and how `flatten` merges submodules into a single netlist.

### Yosys Commands
```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog multiple_modules.v
synth -top multiple_modules
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
show
