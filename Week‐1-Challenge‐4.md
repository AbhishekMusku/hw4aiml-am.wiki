
#  Challenge #4 — LLM-Guided Design of a Spiking Neuron in SystemVerilog

## Overview

Inspired by the paper *“Designing Silicon Brains Using LLMs”*, this challenge explored the design of a **synthesizable Leaky Integrate-and-Fire (LIF) neuron** using only natural language interactions with an LLM (ChatGPT). The objective was to co-design a neuron module through a sequence of prompts and response-refinement loops, while learning how much the LLM can contribute to RTL development.

---


## LIF Neuron Design via LLM Prompts

The following section documents the design and verification of a **Leaky Integrate-and-Fire (LIF) neuron** using LLM-assisted prompts. Additional components such as ReLU and synapse modules will be added in subsequent sections of this page.

### Prompt 1: Kickstarting the Design

**Prompt:**  
*“Can you write a Verilog module for a spiking leaky integrate and fire neuron? Please include a multibit current input and a refractory period.”*

**LLM Response:**
```systemverilog
// Initial version with basic LIF neuron behavior
// (multi-bit input, leak, refractory, threshold)
...
```

**Analysis:**  
The LLM created a complete, synthesizable neuron with parameterization and correct behavior:
- Integration and leakage
- Refractory period with a countdown counter
- Spike generation at threshold

At this stage, **neither overflow nor underflow** were explicitly handled.

---

### Prompt 2: Verilog Compatibility

**Prompt:**  
*“Does Verilog support logic type?”*

**Response Summary:**  
- `logic` is SystemVerilog, not Verilog-2001.
- Use `reg`/`wire` for older tools.
- Fine to use `logic` in SystemVerilog-based flow.

**Analysis:**  
Since our flow supports SystemVerilog, the original usage is acceptable.

---

### Prompt 3: Overflow Handling

**Prompt:**  
*“Does the code take care of overflow of membrane_potential?”*

**Response Summary:**  
- Overflow could occur with values > 255 (8-bit).
- Suggested clamping or widening intermediates.
- Offered a clamped update logic to prevent wraparound.

**Analysis:**  
Although not strictly necessary under current configuration (`THRESHOLD = 100`, `WIDTH = 8`), it was good insight for future-proofing.

---

###  Bonus Prompt: Underflow Check

**Prompt:**  
*“Can you just check membrane potential + current - leak before updating, and clamp it to threshold if needed?”*

**Observation:**  
This led to a conversation about both overflow **and underflow**. The LLM pointed out that subtractive leakage could cause **underflow** when `membrane_potential < LEAK`, which results in unexpected values due to unsigned wraparound.

To fix this, the LLM updated the logic to:

```systemverilog
if (membrane_potential > LEAK)
    membrane_potential <= membrane_potential - LEAK + input_current;
else
    membrane_potential <= input_current;
```

**Analysis:**  
This was not included in the original response — only after prompting. It ensures that when the leak would exceed the current membrane value, we avoid a negative wraparound.  
While **not essential** with `THRESHOLD = 100` and small leak values, it reflects better defensive design.

---

### Prompt 4: Spike Duration

**Prompt:**  
*“Does the code make sure spike is always 0 except when membrane_potential >= THRESHOLD?”*

**Response Summary:**
- Spike is reset at the start of every clock cycle.
- Only raised to `1` for the spike event.
- Guaranteed to be 1-cycle wide.

**Analysis:**  
This avoids stale values on `spike`, which could otherwise persist and confuse downstream logic.

---

### Prompt 5: Final Clean Version (No Clamping)

**Prompt:**  
*“Give me the final code without clamping logic.”*

**Final Response:**
```systemverilog
module lif_neuron #(
    parameter int WIDTH       = 8,
    parameter int THRESHOLD   = 100,
    parameter int LEAK        = 2,
    parameter int REF_PERIOD  = 10
)(
    input  logic                 clk,
    input  logic                 rst_n,
    input  logic [WIDTH-1:0]     input_current,
    output logic                 spike
);

    logic [WIDTH-1:0] membrane_potential;
    logic [$clog2(REF_PERIOD+1)-1:0] ref_counter;
    logic in_refractory;

    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            membrane_potential <= 0;
            ref_counter        <= 0;
            in_refractory      <= 0;
            spike              <= 0;
        end else begin
            spike <= 0; // Default to no spike
            if (in_refractory) begin
                if (ref_counter == REF_PERIOD - 1) begin
                    in_refractory      <= 0;
                    ref_counter        <= 0;
                    membrane_potential <= 0;
                end else begin
                    ref_counter <= ref_counter + 1;
                end
            end else begin
                if (membrane_potential > LEAK)
                    membrane_potential <= membrane_potential - LEAK + input_current;
                else
                    membrane_potential <= input_current;

                if (membrane_potential >= THRESHOLD) begin
                    spike              <= 1;
                    in_refractory      <= 1;
                    ref_counter        <= 0;
                    membrane_potential <= 0;
                end
            end
        end
    end
endmodule
```

**Analysis:**  
This is the final version used — it integrates the underflow fix, drops optional overflow clamp, and has lean logic suitable for synthesis and extension.

---

### Visualization: LIF Neuron Behavior Over Time

The diagram below illustrates how the membrane potential of a Leaky Integrate-and-Fire (LIF) neuron evolves with time. It highlights:
- Integration of input current
- Spiking event when the threshold is crossed
- Reset and entry into the refractory period

![LIF Neuron Behavior](https://github.com/user-attachments/assets/712a2715-8845-4297-834f-d2b1c0228998)

###  Simulation and Testing

To verify the functionality of the LIF neuron module, I prompted Claude to generate a simple testbench. The testbench fed the neuron a repeated current pulse of magnitude 25 and monitored the `spike` output across clock cycles. The clock and reset behavior were modeled using standard always blocks, and the simulation was run long enough to observe spiking behavior and refractory enforcement.

Here’s a snippet from the core of the testbench (`lif_neuron_tb.sv`):

```systemverilog
// Inside initial block
input_current = 0;
#20 rst_n = 1;

#10 input_current = 25;
repeat (20) #10 input_current = 25;

#100 $finish;
```

And a few relevant lines from the simulation output (`Transcript_LIF_Neuron`):

```
# Test Case 2: Threshold crossing - Testing spike generation
# Time=              185000, Current= 30, Membrane=  0, Spike=0, Refractory=1, RefCounter= 8
# Time=              195000, Current= 30, Membrane=  0, Spike=0, Refractory=1, RefCounter= 9
# Time=              205000, Current= 30, Membrane=  0, Spike=0, Refractory=0, RefCounter= 0
# Time=              215000, Current= 30, Membrane= 30, Spike=0, Refractory=0, RefCounter= 0
# Time=              225000, Current= 30, Membrane= 58, Spike=0, Refractory=0, RefCounter= 0
# Time=              235000, Current= 30, Membrane= 86, Spike=0, Refractory=0, RefCounter= 0
# Time=              245000, Current= 30, Membrane=114, Spike=0, Refractory=0, RefCounter= 0
# Time=              255000, Current= 30, Membrane=  0, Spike=1, Refractory=1, RefCounter= 0
...
```

This confirms the following:
- The neuron correctly accumulates membrane potential over time due to the continuous `input_current`.
- A spike is triggered once the threshold is reached (`THRESHOLD = 100`), visible at **Time = 255000**.
- The `spike` returns to 0 immediately after firing and remains suppressed during the **refractory period**, verifying correct timing logic.

While the testbench confirmed the core behavior (integration, spiking, refractory), it didn’t dump internal signals like `membrane_potential`, and it focused only on one type of stimulus. This was sufficient for basic validation but could be extended in future tests to cover edge cases and visualize membrane dynamics in more detail.
