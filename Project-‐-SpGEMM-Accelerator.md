# ECE 410/510 Project: Hardware Acceleration for AI/ML

## Project Overview and Goals

This project, undertaken as part of Portland State University's ECE 410/510 course (Spring 2025), focuses on the design, testing, and benchmarking of a custom co-processor chiplet designed to accelerate parts of an AI/ML algorithm. 

All project-related code, documentation (PDFs), analysis outputs, and other relevant files are centralized and accessible here: [SpGEMM Accelerator](https://github.com/AbhishekMusku/hw4aiml-am/tree/main/SpGEMM%20Accelerator)

## Project Progress Updates

This wiki will be updated weekly to document the ongoing progress of the project, including design decisions, implementation details, encountered challenges, and benchmarking results.

## Week 2: Selecting the AI/ML Algorithm

The primary goal for the first week was to identify and select a suitable AI/ML workload for the hardware acceleration project, ensuring it aligns with the requirements outlined in the ECE 410/510 course materials (w2_codefest.pdf). These requirements include implementing a synthesizable hardware accelerator using HDL, applying HW/SW co-design principles, and choosing a challenging yet feasible problem.

To explore potential project directions, I utilized several Large Language Models (LLMs), including Gemini, Claude, and ChatGPT. I prompted them with the core project constraints and the list of potential AI/ML application areas discussed in class.

This process generated a diverse range of initial project ideas. To further evaluate these options, I requested the LLMs to elaborate on each promising idea by providing assessments of:

- Algorithm Complexity & Software Bottlenecks: Understanding the computational demands and potential performance issues in a software-only implementation.
- Hardware Task & Complexity: Defining the potential hardware accelerator's function and estimating the difficulty of its design and implementation.
- Resource Availability: Assessing the availability of academic papers, tutorials, existing libraries (for software), and relevant hardware design examples or components (for hardware).

Examples of the types of detailed suggestions received during this phase are shown in the screenshots

![image](https://github.com/user-attachments/assets/12506d5f-d1ea-4f9d-9124-a8b62a0e05e6)
![image](https://github.com/user-attachments/assets/14aaa5c7-a558-4819-a244-90e171a9b83a)

After reviewing and comparing the different proposals based on their technical challenges, I selected the Recommendation System - Collaborative Filtering Engine as the target workload for this project. This area presents interesting challenges, particularly in handling sparse data structures efficiently in hardware, and offers a clear goal of accelerating core computational tasks like dot products or similarity calculations.

### Project: Accelerator for Recommendation Systems (Collaborative Filtering Focus - Sparse matrix accelarator)
Following the selection process, the chosen project focuses on developing a hardware accelerator specifically for Recommendation Systems, targeting the computationally intensive Collaborative Filtering algorithms often used within them. The primary objective is to significantly speed up recommendation generation, particularly for large-scale systems.   

Current software-based recommendation systems running on general-purpose CPUs or GPUs often face limitations when dealing with the very large, sparse matrices commonly found in real-world user-item interaction data. These limitations can involve memory bandwidth bottlenecks and inefficient processing patterns.   

Therefore, this project hypothesizes that a dedicated hardware accelerator can provide substantial improvements for these recommendation systems. The initial concept, aims to specifically target the sparse matrix operations (like sparse matrix multiplication) inherent in collaborative filtering algorithms, which are a core component of many recommendation engines. The next steps involve detailed software profiling (Week 3) to precisely identify the bottlenecks within the collaborative filtering code and inform the specific hardware architecture design for the accelerator. This hardware will be implemented using HDL and follow HW/SW co-design principles

## Week 3: Software Baseline Analysis and Bottleneck Identification
To establish a software performance baseline, a Python implementation of the chosen Item-Based Collaborative Filtering algorithm was needed. I utilized the Claude LLM to assist in generating this initial codebase.

Several prompts were required to refine the code to meet the desired specifications, focusing on:
- Implementing the core logic using sparse matrices (scipy.sparse) for efficiency with potentially large, sparse user-item interaction data.
- Including key steps: calculating the item-item similarity matrix (using cosine similarity, involving sparse matrix multiplication), filtering for the top-k similar items, and generating recommendations (another sparse matrix multiplication).
- Adding functionality to generate synthetic test data (generate_test_data) to allow for controlled experiments.

The generated Python script includes the main function item_based_collaborative_filtering, which takes a user-item matrix and the parameter k (number of similar items) as input. Within this function, the computationally intensive steps, particularly the sparse matrix multiplications (normalized_item_user @ normalized_item_user_T for similarity and user_item_matrix_csr @ filtered_item_similarity for recommendations), were identified as the primary candidates for potential hardware acceleration by the MATRaptor concept.

To ensure the software execution time was sufficiently long for meaningful profiling, the parameters within the generate_test_data function were adjusted. Specifically, n_users, n_items, and density were tuned (e.g., n_users=10000, n_items=20000, density=0.02 in the provided example) to create a dataset large enough to yield measurable runtimes for the different stages of the algorithm.

The finalized Python code serves as the foundation for the profiling analysis detailed in the subsequent sections.

The initial version of this baseline software implementation can be found here: [cob1.py](https://github.com/AbhishekMusku/hw4aiml-am/blob/main/SpGEMM%20Accelerator/code_progress/cob1.py)

### Profiling Results and Bottleneck Analysis

To identify performance bottlenecks in the baseline software implementation, the Python code was profiled using the cProfile module, and the results were visualized using SnakeViz. The analysis was performed on the item_based_collaborative_filtering function using the synthetic dataset generated previously.

### Detailed Line Profiling and Hardware Target Confirmation
To gain a more granular understanding of the time spent within the item_based_collaborative_filtering function, the line_profiler tool was employed. This allows for attributing execution time to specific lines of code.

![image](https://github.com/user-attachments/assets/6d1f4f1a-6876-48ba-835c-6a7927711ee2)

The line_profiler output confirmed the findings from cProfile with greater precision. The most time-consuming line within the function was definitively identified as the sparse matrix multiplication used for calculating the item-item similarity:

```
 Line   Hits         Time  Per Hit   % Time  Line Contents
 ==============================================================
  47        1   19793967.0 19793967.0     59.9  item_similarity = normalized_item_user @ normalized_item_user.T 
```

The analysis from Cprofile and line_profiler can be found here: [Profiling](https://github.com/AbhishekMusku/hw4aiml-am/tree/main/SpGEMM%20Accelerator/code_progress) 

    Cprofile and Snakeviz analysis - `snakeviz_analysis.pdf`
    line_profiler analysis - `lprof.txt`

### Decision
Based on these comprehensive profiling results (cProfile, SnakeViz, and line_profiler) and the nature of the input data, the decision was made to focus the hardware acceleration effort specifically on designing an accelerator for sparse x sparse matrix multiplication (SpGEMM).

### Hardware Architecture Selection for SpGEMM Accelerator
With the sparse x sparse matrix multiplication (SpGEMM) identified as the critical bottleneck, the next step involved selecting a suitable hardware architecture approach for the accelerator.

A literature review was conducted using Google Scholar to analyze various published hardware designs specifically targeting SpGEMM acceleration. Several different architectural approaches and techniques were identified from these papers.

To aid in evaluating these potential designs against the project constraints, Deepsearch (CHATGPT) was used. The analysis focused on identifying an architecture that was:

- Feasible for Implementation: Suitable for a single student to design and implement within the course timeframe.
- Verilog Amenable: Could be reasonably described using Verilog for synthesis.
- Time-Constrained: Achievable within the approximate 2-month project duration.

Based on this analysis, which weighed the complexity, potential performance benefits, and implementation feasibility of the researched designs, the MatRaptor architecture was selected as the most promising approach to adapt for this project. Its focus on row-wise products and specific handling of sparse data appeared to offer a good starting point given the project's goals and constraints. The subsequent weeks will focus on designing and implementing a Verilog model based on the core principles of this architecture.

A list of key papers and designs considered during the literature review can be found here: [Literature Survey](https://github.com/AbhishekMusku/hw4aiml-am/tree/main/SpGEMM%20Accelerator/code_progress/literature_survey)


## Week 4: MatRaptor Design Simplification and HW/SW Partitioning

To manage the design complexity inherent in the full MatRaptor architecture, Week 4 focused on defining a streamlined implementation strategy. We are taking a phased approach by partitioning the system into software (Python) and hardware (Verilog) components. This allows for focused development and leverages the strengths of each domain.

**Python Pre-processing Stage:**

The initial stages of the sparse matrix multiplication, up to and including the generation of initial partial products, will be handled in Python. This script is responsible for:
1.  **Matrix A Loading (SpAL functionality):** Reading non-zero elements ($a_{ik}$) from the input sparse matrix A, along with their row ($i$) and column ($k$) indices.
2.  **Matrix B Loading (SpBL functionality):** For each $a_{ik}$ received, fetching the corresponding non-zero elements ($b_{kj}$) from row $k$ of the input sparse matrix B (or A<sup>T</sup> in the case of `rand00.py`), along with their column ($j$) indices.
3.  **Partial Product Generation:** Performing the element-wise multiplication $c_{ij}^{k} = a_{ik} \times b_{kj}$.

The Python script (`rand00.py`) then outputs a stream of these ($c_{ij}^{k}$, $i$, $j$) tuples, effectively providing the individual products that need to be accumulated for the final result.

**Verilog RTL for Merge Operations:**

The Verilog implementation of MatRaptor will then take these ($c_{ij}^{k}$, $i$, $j$) tuples as its primary input. Its core responsibility will be to implement the sophisticated **Merge Operations** detailed in the MatRaptor paper (see Figure 4 and Section IV-A). This includes:
* Managing queues to sort incoming partial products based on their column index ($j$) for a given output row ($i$).
* Accumulating partial products that correspond to the same output matrix cell $C[i,j]$.
* Streaming out the final non-zero elements of the resulting sparse matrix C.

This hybrid approach allows us to de-risk the hardware development by focusing the Verilog RTL on the parallel merge network, which is key to MatRaptor's efficiency, while utilizing Python for the data fetching and initial multiplications.

The Python file can be found here : [rand00.py](https://github.com/AbhishekMusku/hw4aiml-am/blob/main/SpGEMM%20Accelerator/code_progress/rand00.py)

## Week 5: Verilog Queuing Logic - Development and Initial Verification

Work progressed on the Verilog RTL for the MatRaptor Processing Element (PE), focusing on the initial "queuing" stage of the 'Merge Operations' (as per MatRaptor paper). This stage is designed to take partial products ($c_{ij}^{k}$, $i$, $j$) from the Python front-end, store them in queues, and maintain a sorted order by column index ($j$).

**Simplification:** To reduce initial complexity, a **single set of queues** is being implemented, deviating from the dual-set queue architecture in the MatRaptor paper (Figure 5b) which aimed to pipeline merge phases.

**Verification Status:**
Initial simulations of the queuing module have revealed some issues:
* Elements are being duplicated within queues.
* Some input elements appear to be missing from the queues.

![image](https://github.com/user-attachments/assets/4f5961f4-a596-468c-bd95-218a9bdee645)


The initial simulation transcript, testbench, and design files related to this verification can be found here: (https://github.com/AbhishekMusku/hw4aiml-am/tree/main/SpGEMM%20Accelerator/code_progress/imp1)

**Next Steps:**
1.  **Debug Queuing Logic:** Address the identified issues (duplicates, missing elements, sorting).
2.  **Enhance Verification:** Implement more robust testbenches for the queuing module.
3.  **Merging Logic:** Once queuing is stable, proceed to design the subsequent merging stage (accumulation and output).

## Week 6: Verilog Queuing Logic - Modifications

Modified the Queue logic to map incoming elements to queues by using the formula target_queue = in_row % NQ

![image](https://github.com/user-attachments/assets/c591d5e9-f9b7-4419-b1ab-914f66d19b89)


Verified the Queue logic using multiple combinations of inputs and working successfully for different combinations of (prod_value, in_row, in_col).
Successfully changing the queues based on in_col values, stopping and outputting in_ready to 0 on both row_boundary and when a particular queue gets full.

**Next Steps:**
Integrate sorting of input values while queueing phase (phase 1) so that at end of phase I, we would have sorted queues and would be easy to implement merging and accumulation in phase II


## Week 7: Sorting Out the Sorting in Queues
With the queuing logic from Week 6 up and running, Week 7's main goal was to tackle a key challenge: efficiently sorting the partial products c(i,j) inside their queues. Getting this sorting right—based on the column index (j) for each row (i)—is crucial for the MatRaptor's merge and accumulation stages to work smoothly and quickly.

Looked at a few common ways to keep things sorted as new data comes in:

Sequential traversal: Going through the queue one by one for each new item. The issue here was too many clock cycles, which would slow things down.

Combinational for loops: Doing the traversal in combinational logic. This might be faster per operation, but trouble with timing during the synthesis step.

Shifting the queue: Even if traversal was sorted, actually moving all the queue elements to slot a new one in the right place looked tough. For a deep queue (like 256 entries), this could cause real headaches for physical synthesis due to routing congestion.
Looking back at the MatRaptor paper, while it's great for the big picture of merge operations and the overall queuing concept, it doesn't really spell out the specific sorting method for items within the queues during this initial phase.

So, researched other academic papers. Also brainstormed with ChatGPT and Claude to explore different hardware-friendly sorting methods.

This led to a hash-based solution, which looks like a promising way forward. The hope is that this approach will help us sidestep the cycle count, timing, and synthesis problems we anticipated with the other methods.

**Next Steps:**

- Get the hash-based sorting logic designed and coded in Verilog.
- Build solid testbenches to make sure the new sorting works correctly and efficiently.
- Start connecting the sorted queue output to the upcoming merge and accumulation logic.

## Week 8: Implementation of Hash-Based Sorting and Phase 2 Merge Logic
This week focused on advancing the MatRaptor design by implementing and verifying the hash-based sorting mechanism for Phase 1 and beginning the development of the Phase 2 merge logic.

Following the investigation in Week 7, the hash-based sorting logic for Phase 1 has now been fully implemented and successfully verified. This sorting method is designed to efficiently organize partial products c(i,j) within their respective queues by column index (j). This organization is a critical prerequisite for the effectiveness of the subsequent merge and accumulation stages.

With the verification of Phase 1 complete, work has commenced on Phase 2, which encompasses the merge operations. This stage will collect the sorted outputs from the queues and prepare them for final output. To enhance the efficiency of this process and minimize clock cycles, a bitmap has been incorporated into the design. The bitmap serves to track valid data positions across all queues, facilitating quicker data retrieval for the merging process.

**Verification of Phase 2 Output**
To confirm the correctness of the Phase 2 merge logic, its final output was verified against a golden model developed in Python. The results from the Verilog implementation matched the Python model, confirming that this stage is working successfully.

![image](https://github.com/user-attachments/assets/19564441-7c2a-40a6-9aae-c93532543a1b)


**Next Steps:**
- Address the current limitation where the design processes input streams for only a single row at a time.
- Modify the design to enable the continuous streamlining of multiple input rows sequentially.
- Focus on ensuring that the transition between processing different rows occurs without halting or interrupting the data flow.


## Week 9: Continuous Row Processing Achieved and Verified

This week, the SpGEMM accelerator was successfully modified to enable continuous input row processing, eliminating stalls during row transitions. This ensures uninterrupted data flow for full matrix operations.

The complete output matrix from the SystemVerilog module (out.csv) was rigorously verified against a Python golden model. This model compared the hardware's output to its own calculations, logging results to results.csv. The hardware-generated matrix perfectly matched the golden model, confirming correct computation of all non-zero elements. 

![image](https://github.com/user-attachments/assets/eb3c8f97-4258-4e73-bce8-db5b3b934ae3)
![image](https://github.com/user-attachments/assets/6e2d8a68-20ee-4719-9145-500af1562162)

**Next Steps:**

- Scale the design from the current single Processing Element (PE) to an 8-PE configuration to enhance parallelism.
- Perform physical synthesis of the multi-PE design to accurately benchmark performance, power, and area (PPA).


## Week 10: Hardware Synthesis Completed and Performance Validated

### MatRaptor Hardware Implementation
I synthesized my design using Synopsys Design Compiler with the SAED32 28nm technology library to evaluate the hardware performance and acceleration potential of my MatRaptor sparse matrix multiplication accelerator.

**Synthesis Environment:**

Tool: Synopsys Design Compiler Q-2019.12-SP3
Technology: SAED32 28nm RVT library
Operating Conditions: Worst-case (0.95V, 125°C)
Target Clock: 2.0ns period (500 MHz)

**Design Parameters:**

Number of Queues (NQ): 8
Queue Depth: 256 entries per queue
Processing Elements (PE): 1
Data Width: 32-bit
Index Width: 16-bit

**Key Results:**

Timing met with 0.00ns slack - design achieves exactly 500 MHz
Critical path: 1.65ns through queue memory write operations
26 logic levels in longest path (queue selection + data write)
73,066 total cells synthesized successfully

**Note:** Complete synthesis reports can be found here. [synthesis reports](https://github.com/AbhishekMusku/hw4aiml-am/tree/main/SpGEMM%20Accelerator/code_progress/syn/reports)

### Performance Analysis
**Maximum Operating Frequency**
My implementation achieves 500 MHz at worst-case conditions with the configuration of 8 queues × 256 entries per queue for a single processing element. The critical path runs through the queue memory write logic, specifically the path from input column decoding to the final queue register update.

Total Power: 61.1 mW (for 1 PE with 8×256 queues)
- Dynamic Power: 47.6 mW (77.9%)
  - Registers: 46.9 mW (90.6% of dynamic)  
  - Combinational: 0.7 mW (9.4% of dynamic)
- Leakage Power: 13.5 mW (22.1%)

The power is dominated by register switching from the 8 queues × 256 entries = 2048 total queue storage locations, which makes sense for a sparse matrix accelerator where data storage and movement are the primary operations.

**Area Utilization**

- Total cell area: 260,632 units²
- 73,066 cells total: 55,635 combinational + 17,431 sequential
- Register-heavy design: 23.8% sequential cells
- Queue storage dominates: 8 queues × 256 entries × 32-bit data = 65,536 storage bits

![image](https://github.com/user-attachments/assets/e40054a9-90e9-423a-a110-bacbee4259b6)

## Baseline Implementation & Benchmarking
**Implementation Details**
This baseline implementation uses pure Python with nested for-loops operating on dense NumPy matrices (non-sparse, non-COO/CSR format). The collaborative filtering algorithm performs item-based similarity computation followed by recommendation generation.

**Key Implementation Characteristics:**

Dense matrix operations using standard NumPy arrays
Triple-nested for-loops for matrix multiplication (basic_matrix_multiply())
No sparse optimizations - all zero entries are explicitly stored and computed
Sequential processing with no parallelization
Baseline for future Verilog co-processor acceleration

**Benchmarking Methodology**
Performance was measured across three matrix sizes (250×250, 500×500, 750×750) representing user-item matrices of varying scale.
Two key timing measurements:

Total Collaborative Filtering Time - End-to-end algorithm execution including normalization, similarity computation, filtering, and recommendation generation
SpGEMM Core Time - Isolated timing of the item similarity matrix multiplication: item_similarity = normalized_item_user × normalized_item_user.T

**Hardware Environment:**

Single-threaded CPU execution
Dense matrix storage (float32)
No cache optimizations or vectorization

![image](https://github.com/user-attachments/assets/00936c40-407c-43f7-b58f-42740a132996)

![image](https://github.com/user-attachments/assets/4edb5fcf-fea6-4b55-a978-f93b64cfaa51)


**Results Summary**
The SpGEMM operation for item similarity computation emerges as the primary computational bottleneck, consuming 46-55% of total execution time and exhibiting O(n³) scaling behavior. This baseline establishes clear acceleration targets for the planned Verilog co-processor implementation.

## Advanced Sparse Implementation & Benchmarking

**Implementation Details**
This advanced implementation utilizes SciPy sparse matrices (CSR format) with optimized sparse linear algebra operations. The collaborative filtering algorithm leverages scipy.sparse for efficient storage and computation of sparse matrix operations.
Key Implementation Characteristics:

**Sparse CSR matrix format for memory-efficient storage**
SciPy sparse linear algebra for optimized SpGEMM operations
Vectorized operations replacing nested for-loops
Memory-efficient storage (only non-zero elements stored)
Production-ready sparse matrix libraries

**Benchmarking Methodology**
Performance was measured across three matrix sizes (250×250, 500×500, 750×750) using the same user-item matrix dimensions as the baseline implementation.
Key Timing Measurements:

Total Collaborative Filtering Time - Complete algorithm execution including similarity computation, filtering, and recommendation generation
SpGEMM Core Time - Isolated sparse matrix multiplication: normalized_item_user @ normalized_item_user.T

**Matrix Characteristics:**

Input format: CSV with (user_id, item_id, rating) tuples
Sparse CSR storage format
100% density (fully populated matrices for comparison)

![image](https://github.com/user-attachments/assets/b21ac702-2e4f-444e-9227-93044e1bf0cf)

![image](https://github.com/user-attachments/assets/e34e7e3f-97b3-426b-82cf-06b6d111c4f0)


**Results Summary**
The sparse implementation achieves ~1000× performance improvement over the dense baseline, with execution times in milliseconds rather than seconds. SpGEMM is no longer the primary bottleneck, consuming only 0-27% of total execution time compared to 46-55% in the dense version.

## Hardware-Accelerated Implementation & Benchmarking
**Implementation Details**
This hardware-accelerated implementation utilizes a MatRaptor-inspired SpGEMM co-processor integrated into a 3-stage collaborative filtering pipeline. The design demonstrates successful hardware acceleration of the sparse matrix multiplication bottleneck identified in previous benchmarks.

**Key Implementation Characteristics:**

3-stage pipeline: Preprocessing → Hardware SpGEMM → Post-processing
MatRaptor SystemVerilog core implementing row-wise product approach with queue-based merge
500 MHz clock frequency with cycle-accurate timing measurement
Scaled integer processing (65536 scale factor) for fixed-point hardware compatibility
Streaming data interface via CSV files for hardware-software integration

**Pipeline Architecture:**

cob_part1.py: Matrix normalization and partial products generation
MatRaptor Verilog Core: Hardware SpGEMM execution with testbench timing
cob_part3.py: Similarity filtering and recommendation generation

**Benchmarking Methodology**
Performance was measured across three matrix sizes (250×250, 500×500, 750×750) using the same collaborative filtering algorithm as baseline implementations.
**Comprehensive Timing Measurements:**

Total Collaborative Filtering Time - Complete 3-stage pipeline execution
Hardware SpGEMM Time - Isolated Verilog core execution with nanosecond precision
Individual stage timing for pipeline analysis and optimization

**Hardware Environment:**

SystemVerilog simulation at 500 MHz (2ns clock period)
Cycle-accurate timing measurement in testbench
Single PE configuration for validation and timing analysis

![image](https://github.com/user-attachments/assets/9df8665b-abf1-417f-b56e-e2d0b8757d90)

![image](https://github.com/user-attachments/assets/7df4b594-ab39-4b27-8c99-4b225cb6a6bc)

**Results Summary**
The hardware-accelerated implementation achieves dramatic SpGEMM acceleration, completely eliminating the computational bottleneck identified in baseline benchmarks. SpGEMM execution time reduced from 46-55% to 0.18-0.25% of total collaborative filtering time.
**Hardware SpGEMM Performance:**

Execution times: 0.000148s to 0.003137s (microsecond scale)
Clock cycles: 74,037 to 1,568,697 cycles at 500 MHz
SpGEMM now represents <0.25% of total execution time

## Performance Results Summary (Excluding Communication Overhead)

![image](https://github.com/user-attachments/assets/329b307a-d388-4278-82f0-2f999e7cdf47)

![image](https://github.com/user-attachments/assets/c391f592-854b-46ae-9094-a8db0c1993c0)

![image](https://github.com/user-attachments/assets/51b2fa06-bc08-4cdb-8484-9c024f394d64)

## Speedup

![image](https://github.com/user-attachments/assets/995a47bd-e9de-489e-92c2-9e9ab698df61)

![image](https://github.com/user-attachments/assets/359aa357-f469-4dcc-a43a-0a449102fef4)

The MatRaptor-inspired hardware co-processor not only achieved over 50,000× SpGEMM speedup compared to the original dense implementation, but also outperformed the highly optimized sparse software libraries by 3-9× in pure SpGEMM execution speed. While the advanced sparse approach proved faster overall due to minimal preprocessing overhead, the co-processor demonstrated superior computational performance for the core matrix multiplication operation itself. The hardware reduced SpGEMM to just 0.18-0.25% of total execution time and achieved 200× overall speedup vs the dense baseline, successfully transforming collaborative filtering from a compute-bound to a preprocessing-bound algorithm.

**Important Note:** These results measure only core computational performance without CPU-to-co-processor communication overhead. The next design iteration will incorporate an SPI interface module to enable realistic system integration and measure actual data transfer costs, which could impact performance for smaller matrices. Nevertheless, this validates that specialized hardware acceleration can exceed even state-of-the-art software optimizations for targeted computational kernels, proving the effectiveness of co-processor designs for machine learning workloads.

## Week 11: Implementation of SPI Interface and Cocotb Verification Framework for Hardware-Software Integration

To enable seamless communication between the Python preprocessing stage and the MatRaptor hardware core, I implemented a custom SPI (Serial Peripheral Interface) module that bridges the software-hardware boundary in the collaborative filtering pipeline.

### SPI Interface Architecture
The SPI interface (simple_spi_interface.sv) serves as a critical communication link, receiving partial product data from Python and delivering it to the MatRaptor core in the proper format. The interface handles:
Frame Structure & Data Format:

**Frame Size: 9 bytes (72 bits total)**

- Data Layout: [VALUE 32b][ROW 16b][COL 16b][FLAGS 8b]
- Transmission: MSB-first, serial bit-by-bit transfer
- Last Element Flag: Embedded in the FLAGS field for row boundary detection

**Clock Domain Crossing:**

- System Clock: 500 MHz (2ns period) for MatRaptor core
- SPI Clock: 25 MHz (40ns period) controlled by Python testbench
- Clock Ratio: 20:1 (500 MHz system : 25 MHz SPI)
- Synchronization: Toggle-based signal crossing with dual flip-flop synchronizer
- Edge Detection: Proper pulse generation for frame completion events

**Key Technical Features:**

- Frame Capture: Automatic 72-bit shift register with completion detection
- Backpressure Support: Proper handshaking via in_valid/in_ready signals
- Data Integrity: Complete frame buffering before system clock domain transfer
- Robust Parsing: Automatic field extraction for value, row, column, and control flags

### Cocotb Verification Framework
The SPI interface verification leveraged cocotb (Coroutine-based Cosimulation Testbench), a Python-based verification framework that enabled sophisticated hardware-software co-simulation:
Cocotb Integration Benefits:

- Python-Native Testing: Direct integration with existing Python preprocessing pipeline
- Coroutine-Based Control: Precise timing control using async/await syntax
- Mixed-Language Simulation: Seamless interaction between Python test scripts and SystemVerilog hardware
- Real-Time Verification: End-to-end pipeline testing with actual collaborative filtering data

**Testbench Architecture (test_spi.py):**

- Multi-Stage Pipeline Test: Complete preprocessing → hardware → post-processing verification
- SPI Protocol Implementation: Bit-accurate SPI transmission with proper CS/MOSI/CLK signaling
- Timing-Accurate Simulation: Precise clock domain relationship verification
- Golden Model Validation: Hardware output verification against Python reference

**Integration Statistics**
The SPI interface successfully enabled end-to-end pipeline operation with the following characteristics:

- Frame Transmission Rate: 25 MHz SPI clock (2.88 μs per 72-bit frame)
- Throughput: ~347,000 frames per second theoretical maximum
- Zero Data Loss: All partial products correctly transmitted and verified via cocotb
- Synchronization Overhead: ~2-3 system clock cycles per frame for clock domain crossing
- Pipeline Efficiency: Seamless integration between 3-stage collaborative filtering pipeline

Verification Coverage: 100% functional verification through cocotb test suite

This implementation demonstrates effective hardware-software co-design, combining the power of cocotb's Python-based verification environment with custom SPI communication protocols. The framework allowed for rapid iteration and debugging while maintaining the precision needed for cycle-accurate hardware validation.

### MatRaptor Collaborative Filtering Pipeline Architecture

![image](https://github.com/user-attachments/assets/4ce61109-73b3-48f9-bd46-2ea91ee52c4b)

## Week 11: End-to-End Pipeline Benchmarking and Performance Validation

With the complete SPI interface and cocotb verification framework in place, I conducted comprehensive benchmarking of the entire collaborative filtering pipeline using a 250×250 user-item matrix to demonstrate the 

### MatRaptor co-processor's performance characteristics.
MatRaptor Co-Processor Performance Metrics

The hardware-accelerated pipeline delivered the following standalone performance characteristics:

**Hardware Core Performance:**

- SpGEMM Execution Time: 0.126823 seconds (126.8 milliseconds)
- Total Frames Processed: 41,719 partial product frames
- Data Transferred: 375,471 bytes via SPI interface
- SPI Throughput: 23.68 Mbps sustained data transfer rate

**Complete Pipeline Performance:**

- Total Pipeline Time: 0.192615 seconds (192.6 milliseconds)
- Software Preprocessing: 0.050695 seconds (26.3% of total)
- Hardware Execution: 0.126823 seconds (65.8% of total)
- Software Post-processing: 0.015098 seconds (7.8% of total)
- End-to-End Verification: 100% accuracy via cocotb golden model validation

### Collaborative Filtering Performance Comparison (250×250 Matrix)

![image](https://github.com/user-attachments/assets/0aec6dae-81ec-4251-be97-d225ad656e7f)
![image](https://github.com/user-attachments/assets/20c46e17-2460-4907-a853-3c671e6b5c47)


**Key Insights:**
 The MatRaptor co-processor achieved 68.6× speedup over the dense baseline, demonstrating significant acceleration potential. While optimized sparse libraries achieved superior overall performance, the hardware approach provides dedicated computational resources and establishes a foundation for multi-PE scaling.


