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

`
Col | Expected     | SV Output    | Match
----+--------------+--------------+------
  0 |  7341.000000 |  7341.000000 | ✓
  1 | 10476.000000 | 10476.000000 | ✓
  2 |  6761.000000 |  6761.000000 | ✓
  3 |  9429.000000 |  9429.000000 | ✓
  6 |  1600.000000 |  1600.000000 | ✓
  7 |  3620.000000 |  3620.000000 | ✓
  9 |  2240.000000 |  2240.000000 | ✓
 10 |  3170.000000 |  3170.000000 | ✓
 11 |  2160.000000 |  2160.000000 | ✓
 13 |   704.000000 |   704.000000 | ✓
 15 |   609.000000 |   609.000000 | ✓
 16 |  2160.000000 |  2160.000000 | ✓
 18 |    33.000000 |    33.000000 | ✓
 19 |  1359.000000 |  1359.000000 | ✓
 20 |  1813.000000 |  1813.000000 | ✓
 21 |  2372.000000 |  2372.000000 | ✓
 22 |   362.000000 |   362.000000 | ✓
 23 |   500.000000 |   500.000000 | ✓
 25 |    43.000000 |    43.000000 | ✓
 29 |   367.000000 |   367.000000 | ✓
 30 |   230.000000 |   230.000000 | ✓
 31 |   840.000000 |   840.000000 | ✓
 33 |   920.000000 |   920.000000 | ✓
 34 |  1244.000000 |  1244.000000 | ✓
 35 |    94.000000 |    94.000000 | ✓
 36 |  2517.000000 |  2517.000000 | ✓
 37 |   819.000000 |   819.000000 | ✓
 38 |  1508.000000 |  1508.000000 | ✓
 39 |  1211.000000 |  1211.000000 | ✓
 41 |  1959.000000 |  1959.000000 | ✓
 43 |  2156.000000 |  2156.000000 | ✓
 45 |  1200.000000 |  1200.000000 | ✓
 46 |  2156.000000 |  2156.000000 | ✓
 49 |   448.000000 |   448.000000 | ✓
 51 |   764.000000 |   764.000000 | ✓
 53 |   588.000000 |   588.000000 | ✓
 54 |  2072.000000 |  2072.000000 | ✓
 55 |   980.000000 |   980.000000 | ✓
 56 |   490.000000 |   490.000000 | ✓
 57 |  1700.000000 |  1700.000000 | ✓
 59 |  1435.000000 |  1435.000000 | ✓
 60 |  3512.000000 |  3512.000000 | ✓
 62 |   494.000000 |   494.000000 | ✓
 63 |    60.000000 |    60.000000 | ✓
 65 |  1779.000000 |  1779.000000 | ✓
 66 |   385.000000 |   385.000000 | ✓
 69 |   931.000000 |   931.000000 | ✓
 70 |   125.000000 |   125.000000 | ✓
 72 |  1040.000000 |  1040.000000 | ✓
 74 |  1664.000000 |  1664.000000 | ✓
 79 |  2367.000000 |  2367.000000 | ✓
 81 |    64.000000 |    64.000000 | ✓
 85 |   928.000000 |   928.000000 | ✓
 86 |  2352.000000 |  2352.000000 | ✓
 91 |   884.000000 |   884.000000 | ✓
 94 |   264.000000 |   264.000000 | ✓
 95 |  3510.000000 |  3510.000000 | ✓
 98 |  1034.000000 |  1034.000000 | ✓
 99 |   495.000000 |   495.000000 | ✓
----+--------------+--------------+------
✅ PASS: All outputs match!
'

**Next Steps:**

