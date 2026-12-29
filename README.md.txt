Digital Controller (Simulated)

1. Project Objective

To design and simulate a simple digital controller using Verilog HDL and verify its functionality through simulation.

2. Tools Used

- Xilinx Vivado
- Verilog HDL
- Vivado Behavioral Simulation

3. Design Description

The controller accepts four inputs:

- reset
- enable
- input_a
- input_b

It generates one output, controller_out.

4. Design Logic

The Boolean expression used is:

controller_out = ~reset & enable & input_a & input_b

The output becomes HIGH only when reset is LOW and all other inputs are HIGH.

5. Implementation

The digital controller was implemented using synthesizable Verilog HDL. A separate testbench was developed to apply all 16 possible input combinations.

6. Validation

Behavioral simulation was performed using Xilinx Vivado.

The testbench applies all 16 input combinations and displays the expected and observed outputs.

Validation evidence:

- Simulation waveform screenshot
- Simulation console output screenshot

7. Assumptions and Decisions

- All inputs are treated as single-bit digital signals.
- Reset is active HIGH.
- Reset has priority over the enable and data inputs.
- The output is a combinational logic function.
- Test inputs are synthetic values created for verification.

8. Limitations

- This is a simulated digital controller.
- No physical hardware implementation was performed.
- Timing and hardware performance were not evaluated.
- Verification covers all 16 binary input combinations but does not separately test unknown or high-impedance states.

9. Conclusion

The digital controller was implemented using Verilog HDL and verified through behavioral simulation in Vivado.