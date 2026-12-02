# Day 1: Introduction to Verilog RTL Design and Synthesis

This folder documents the Day 1 labs of the **SKY130 RTL Design and Synthesis Workshop**, covering RTL simulation with Icarus Verilog and logic synthesis with Yosys using the SkyWater 130nm PDK.

---

## 🛠️ Tools & Technology Used
* **Simulator:** `iverilog` & `vvp`
* **Waveform Viewer:** `gtkwave`
* **Synthesis Tool:** `yosys`
* **Standard Cell Library:** `sky130_fd_sc_hd__tt_025C_1v80.lib`

---

## 📂 Lab 1: RTL Simulation (`good_mux.v`)
Simulated a 2:1 Multiplexer (`good_mux.v`) using its testbench (`tb_good_mux.v`) to verify functional correctness before synthesis.

### Commands Executed
```bash
iverilog good_mux.v tb_good_mux.v -o good_mux.out
vvp good_mux.out
gtkwave tb_good_mux.vcd
