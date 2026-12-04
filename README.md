Tools Used:

Simulator: iverilog & vvp

Waveform Viewer: gtkwave

Logic Synthesis: yosys

Standard Cell Library: sky130_fd_sc_hd__tt_025C_1v80.lib

5-Day Overview:

Day 1: Introduction to Verilog RTL Design & Synthesis

Simulated a 2:1 multiplexer (good_mux.v) using iverilog and verified waveforms in gtkwave.

Synthesized RTL to a Sky130 gate-level netlist using Yosys (synth and abc -liberty).

Day 2: Timing Libraries, Hierarchical vs. Flat Synthesis & Flop Coding Styles

Explored .lib PVT corners (tt_025C_1v80).

Compared hierarchical vs. flat synthesis (flatten) on multiple_modules.v.

Synthesized D-flip-flops with asynchronous reset, asynchronous set, and synchronous reset, and observed power-of-2 multiplication optimizations.

Day 3: Combinational & Sequential Logic Optimizations

Applied Boolean simplification and constant propagation (opt_clean -purge) on combinational circuits (opt_check.v to opt_check4.v).

Verified sequential constant propagation (dff_const1.v to dff_const5.v) and unused register bit pruning (counter_opt.v).

Day 4: Gate-Level Simulation (GLS) & Synthesis–Simulation Mismatch

Verified post-synthesis netlists against original testbenches using primitives.v and sky130_fd_sc_hd.v (ternary_operator_mux.v).

Demonstrated synthesis–simulation mismatches caused by incomplete sensitivity lists (bad_mux.v) and improperly ordered blocking assignments (blocking_caveat.v).

Day 5: Optimization in Synthesis (if, case, for & generate)

Observed unintended latch inference from incomplete if (incomp_if.v) and case (incomp_case.v, partial_case_assign.v) statements, plus overlapping case mismatches (bad_case.v).

Built scalable hardware using for loops and generate blocks (mux_generate.v, demux_generate.v, rca.v).
