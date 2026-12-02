# Day 1: Introduction to Verilog RTL Design and Synthesis

This repository documents the Day 1 labs of the **SKY130 RTL Design and Synthesis Workshop**, covering RTL simulation with Icarus Verilog and logic synthesis with Yosys using the SkyWater 130nm PDK.

---

## 🛠️ Tools & Technology Used
* **Simulator:** `iverilog` & `vvp`
* **Waveform Viewer:** `gtkwave`
* **Synthesis Tool:** `yosys`
* **Standard Cell Library:** `sky130_fd_sc_hd__tt_025C_1v80.lib`

---

## 📂 Lab 1: RTL Simulation (2:1 Multiplexer - `good_mux.v`)

### Commands Executed
```bash
cd ~/VSD-RTL/sky130RTLDesignAndSynthesisWorkshop/verilog_files
iverilog good_mux.v tb_good_mux.v -o good_mux.out
vvp good_mux.out
gtkwave tb_good_mux.vcd
