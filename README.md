# Otsu-HW-SW-Codesign
Implementation of Otsu's automatic image thresholding algorithm (v1 and High-Level Synthesis versions).
## Problem Statement and Algorithm.
<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/42e7b8ff-27e7-4da9-aa38-02e833ce7f2a" />
<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/d17018f8-5465-46e7-b0dd-6f1fa4676a1a" />

I started by understanding the algorithm in software and establishing a golden reference. Otsu automatically determines an optimal threshold to separate the foreground and background of an image.
 ## Hardware–software architecture

<img width="320" height="263" alt="image" src="https://github.com/user-attachments/assets/c7eeb645-c5a4-4ef3-94d9-2edbac098eeb" />
 
I analysed the algorithm and partitioned it based on computational characteristics. Histogram generation and thresholding were assigned to the FPGA for parallel processing, while statistical threshold selection remained on the ARM processor.

I explored how C++ can be converted into dedicated hardware using Vitis HLS. I used pipelining to improve throughput, loop unrolling to enable parallel processing and array partitioning to address memory access bottlenecks.

# C Simulation
<img width="959" height="566" alt="image" src="https://github.com/user-attachments/assets/eb6a26cd-6ab5-400a-b9d7-4c07add711f7" />

# Baseline and optimised HLS synthesis reports
I compared the baseline and optimised architectures using synthesis reports. My objective was not simply to achieve the lowest latency, but to understand the trade-off between throughput, resource consumption and timing.

# HLS Schedule Viewer

<img width="959" height="565" alt="image" src="https://github.com/user-attachments/assets/dcea6e27-fe9d-4dc6-becf-8b511fbe0f95" />

The Schedule Viewer helped me understand how the HLS compiler schedules operations across clock cycles. I investigated how memory access limitations and loop dependencies can restrict parallelism."


# C/RTL co-simulation waveform

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/44b8dea5-6f0d-4714-ae22-b039a0fed9b7" />
After synthesis, I used C/RTL co-simulation to verify that the generated hardware behaved consistently with the C++ reference model. I also investigated the AXI streaming protocol and packet boundaries.


<img width="736" height="299" alt="image" src="https://github.com/user-attachments/assets/9e490ffa-bb36-45d9-88f9-6c487daa3953" />


"After packaging the accelerator as a reusable IP, I integrated it with the Zynq processing system in Vivado. AXI4-Lite handles configuration, AXI4-Stream carries image data and DMA transfers data between DDR memory and the accelerator."

Be prepared to point at each component and explain its purpose.

HLS provides an early estimate of performance, but physical implementation is necessary to confirm timing closure. I examined the implemented design to understand how placement, routing and hardware resources affect the final result."

This shows that you understand the difference between HLS synthesis estimates and actual FPGA implementation.

I developed the embedded software around the ARM processor's role as the system supervisor. It configures the accelerator, manages DMA transfers, calculates the threshold and coordinates hardware execution. I also studied cache coherency and memory-mapped register access.

The reference hardware–software implementation achieved approximately an 11.66-times speedup while maintaining the same threshold value. This demonstrates the potential performance benefit of moving repetitive pixel-processing operations into programmable logic.

One particularly interesting observation from the reference design was that the HLS implementation consumed more LUTs than the hand-written RTL implementation.

<img width="326" height="353" alt="image" src="https://github.com/user-attachments/assets/2c149987-b7da-40b3-86fa-ee54b3146d3c" />


This helped me understand that HLS is not automatically better in every performance metric. Its major advantage is developer productivity, higher abstraction and rapid design-space exploration.

As a Technical Marketing Engineer, I would recommend the appropriate approach based on the customer's performance requirements, resource constraints and time to market.
