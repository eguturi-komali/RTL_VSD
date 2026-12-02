# Day 3: Combinational and Sequential Logic Optimizations

This folder documents the Day 3 labs of the **SKY130 RTL Design and Synthesis Workshop**, covering combinational constant propagation, Boolean logic optimization, sequential constant propagation, and unused output optimization in Yosys.

---

## 🛠️ Tools & Technology Used
* **Simulator:** `iverilog` & `vvp`
* **Waveform Viewer:** `gtkwave`
* **Synthesis Tool:** `yosys`
* **Standard Cell Library:** `sky130_fd_sc_hd__tt_025C_1v80.lib`

---

## 📂 Lab 1: Combinational Logic Optimizations
Used `opt_clean -purge` and `abc -liberty` in Yosys to observe constant propagation and Boolean simplification across single and hierarchical modules.

### Yosys Commands (Example: `opt_check.v`)
```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog opt_check.v
synth -top opt_check
opt_clean -purge
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
show
write_verilog -noattr opt_check_net.v
