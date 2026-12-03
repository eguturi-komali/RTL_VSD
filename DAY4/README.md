1. Gate-Level Simulation (GLS)
What it is: GLS is the process of running the original testbench against the synthesized gate-level netlist (instead of the RTL code) using the standard cell Verilog models (primitives.v and sky130_fd_sc_hd.v).

Why it is needed: It verifies that the logical functionality of the design remains intact after synthesis and ensures there are no timing or coding-style mismatches between RTL and actual hardware gates.

Example (ternary_operator_mux.v): A 2:1 multiplexer written with the ternary operator (assign y = sel ? i1 : i0;) synthesizes into a sky130_fd_sc_hd__mux2_1 cell. The post-synthesis GLS waveform matches the RTL simulation waveform 100%.

2. Synthesis–Simulation Mismatch
A synthesis–simulation mismatch occurs when the RTL simulation behaves differently from the synthesized hardware (GLS). Two common causes are:

A. Incomplete Sensitivity List (bad_mux.v)
Cause: In an always @(sel or i0) block, if an input signal (like i1) is missing from the sensitivity list, the RTL simulator only updates the output when sel or i0 changes—causing the output to hold its previous value (latch behavior) when i1 changes.

Synthesis Behavior: Synthesis tools like Yosys ignore incomplete sensitivity lists for combinational blocks and synthesize a pure 2:1 multiplexer (sky130_fd_sc_hd__mux2_1).

Result: RTL simulation shows latch-like behavior, while GLS shows proper mux behavior.

Fix: Always use always @(*) (or always @*) for combinational logic.

B. Blocking Assignments in Combinational Blocks (blocking_caveat.v)
Cause: Blocking assignments (=) execute sequentially in the exact order they are written. If a signal is read before it is assigned in a combinational always block, the RTL simulator uses the old value from the previous evaluation, creating unintended sequential/latch-like behavior.

Synthesis Behavior: Yosys converts the logic into concurrent combinational gates, where signals propagate continuously.

Result: The RTL simulation output differs from the GLS output.

Fix: Order blocking assignments properly in combinational blocks (assign before reading), and always use non-blocking assignments (<=) for sequential (posedge clk) logic.
