# Project Overview: Binary LIF Neuron Implementation

This repository documents the work for Challenge #19, focusing on the implementation of a binary Leaky Integrate-and-Fire (LIF) neuron. The primary goal of this challenge is to understand the fundamental principles of this type of neuron and to practically implement it, using SystemVerilog. This wiki will detail the design, implementation, and testing of the binary LIF neuron.

## Initial Implementation Strategy
The first version of the LIF neuron was implemented avoiding the initial complexities of handling real numbers within the HDL environment, thereby allowing for a quicker path to a basic functional design of the neuron's core mechanisms.

## Implementation 2: Fractional Numbers
After getting the basic LIF neuron working with whole numbers, the design was updated to handle fractional values for things like the leak factor (λ) and potential (P(t)). This is done using a hardware-friendly fixed-point approach.

### This SystemVerilog code handles fractions using a fixed-point method:

Format: Each number uses WIDTH total bits. FRAC_BITS of these store the fractional part, while the rest (WIDTH - FRAC_BITS) store the whole number part (a Q8.8 format if WIDTH=16 and FRAC_BITS=8).

Key Math:

Multiplication: The product of potential * leak_factor is right-shifted by FRAC_BITS to keep the "decimal point" correct.
Adding Input: A binary input_spike (0 or 1) is scaled up by left-shifting it by FRAC_BITS before adding it to the potential.
Overall: THRESHOLD and RESET_VAL also follow this fixed-point format. This approach allows fractional calculations using simple integer operations (shifts, additions, multiplications), which is efficient for hardware.

## Verifying the Neuron: The Testbench
To make sure the binary LIF neuron works as expected, a SystemVerilog testbench was created. This testbench is designed to run the neuron through several key scenarios, primarily by adjusting the leak_factor (lambda) and the input stimuli for each test case. The goal was to cover the four specific behaviors outlined in the original challenge requirements.

### Test Scenarios Covered:

### The testbench specifically checks these four situations:

Constant Input Below Threshold: The neuron receives input, but it's not enough to make it fire, even with some accumulation. (This corresponds to Test Case 1 in the testbench code).
Accumulating Input to Threshold: The neuron receives repeated inputs that build up its potential until it eventually fires. (This corresponds to Test Case 2).
Leakage with No Input: After charging the neuron's potential (but not enough to fire), the input is removed to observe the potential leaking away over time. (This corresponds to Test Case 3).
Strong Input, Immediate Spiking: The neuron is given conditions (or a strong enough input spike when already near threshold) that cause it to fire very quickly. (This corresponds to Test Case 4, which uses a force statement in the testbench to set a high initial potential).
To achieve these different conditions, the testbench adjusts the leak_factor for some tests and carefully sequences the input_spike signals. A helper function (fixed_to_real) and $display statements within the testbench are used to monitor the neuron's internal potential (in a more human-readable format) and its spiking behavior throughout the simulation. 

## Project Files & Running the Simulation

`bln.sv`: This is the core SystemVerilog file containing the design for the Binary LIF Neuron.

`tb.sv`: This SystemVerilog file is the testbench, written to simulate and check the behavior of the bln.sv neuron design.

`run.do`: This script, contains the commands needed to compile both bln.sv and tb.sv, and then to launch the simulation.

`TranscriptWoF`: This file is a simulation transcript. It captures the output and messages from a specific simulation run.

###  Run the Simulation in QuestaSim

In the Tcl console within QuestaSim, execute the command `do run.do`