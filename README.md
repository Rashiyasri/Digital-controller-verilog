Digital Controller – Verilog Simulation

Project Overview

This project focuses on the design and functional simulation of a Digital Controller using Verilog HDL. The design was developed and verified using Xilinx Vivado to evaluate its logical behavior under different input combinations.

Objectives

- Develop a digital controller using Verilog HDL.
- Perform functional simulation using Xilinx Vivado.
- Verify output behavior for all 16 input combinations.
- Observe signal transitions through simulation waveforms.
- Document simulation timing, validation results, assumptions, and limitations.

Tools and Technologies

- HDL: Verilog
- Simulation Tool: Xilinx Vivado
- Simulation Type: Behavioral Simulation
- Documentation: Notepad / PDF

Project Structure

Digital_Controller_Task4/
│
├── 01_Source_Code/
│   ├── digital_controller.v
│   └── digital_controller_tb.v
│
├── 02_Simulation_Evidence/
│   ├── simulation_waveform.png
│   ├── input_output_verification.png
│   └── simulation_success.png
│
├── 03_Timing_Analysis/
│   └── timing_and_results.txt
│
├── 04_Validation/
│   ├── truth_table.txt
│   └── validation_results.txt
│
├── 05_Documentation/
│   ├── project_report.pdf
│   └── design_decisions_and_limitations.txt
│
└── README.md

Simulation Configuration

The testbench uses the following timescale:

`timescale 1ns / 1ps

- Time Unit: 1 ns
- Time Precision: 1 ps
- Observed Simulation Duration: 160 ns

Validation and Results

The design was verified through functional simulation.

- All 16 input combinations were tested.
- Output responses were checked against the expected truth table.
- Simulation waveforms were examined.
- No unexpected unknown or high-impedance output states were observed during the verified test cases.
- Functional simulation completed successfully.

Design Assumptions and Limitations

Assumptions

- The expected truth table serves as the reference for output verification.
- The supplied design and testbench are used as simulation inputs.
- Functional behavior is evaluated through the Vivado simulation environment.

Limitations

- The project is limited to functional simulation.
- No physical hardware implementation was performed.
- Actual hardware propagation delays and real-world performance were not measured.
- Results are based on the tested input combinations.

Conclusion

The Digital Controller was successfully implemented and functionally simulated using Verilog HDL and Xilinx Vivado.

The simulation results demonstrated that the controller produced the expected output behavior for all 16 tested input combinations. Timing observations and validation evidence were documented to support the results.

Author

Rashiyasri S.

Electronics and Communication Engineering

Project Status

Completed – Functional Simulation and Documentation