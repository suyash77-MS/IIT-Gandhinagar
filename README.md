🏆 #IIT Gandhinagar – VSD RISC-V SoC Tapeout Program

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/799c16ad-9e69-4c35-8e1e-2be1aaeaadb3" />


🚀 Overview

A silicon-proven, open-source SoC design journey where I learned the complete RTL-to-GDS flow on Sky130 PDK, starting from Verilog RTL, simulation, synthesis, optimizations, GLS, and tapeout methodologies.
This program by VSD and IIIT Gandhinagar gave me hands-on exposure to industry-grade open-source EDA tools and real fabrication-ready workflows.

🔧 Tools & Technologies Used


<img height="28" src="https://img.shields.io/badge/Icarus%20Verilog-FF4500?logo=verilog&logoColor=white"> <img height="28" src="https://img.shields.io/badge/GtkWave-4B8BBE?logo=waveform&logoColor=white"> <img height="28" src="https://img.shields.io/badge/Yosys-FFD700?logo=logic&logoColor=black"> <img height="28" src="https://img.shields.io/badge/OpenSTA-1E90FF?logo=timing&logoColor=white"> <img height="28" src="https://img.shields.io/badge/OpenROAD-228B22?logo=flow&logoColor=white"> <img height="28" src="https://img.shields.io/badge/Magic%20VLSI-6A0DAD?logo=magic&logoColor=white"> <img height="28" src="https://img.shields.io/badge/KLayout-FF0000?logo=layout&logoColor=white"> <img height="28" src="https://img.shields.io/badge/OpenLane-007ACC?logo=eda&logoColor=white"> <img height="28" src="https://img.shields.io/badge/SKY130%20PDK-FF6600?logo=chip&logoColor=white">


📚 Key Concepts Learned

📐 Verilog RTL Design & Simulation

RTL coding best practices (blocking vs non-blocking, sensitivity lists)

Writing testbenches with Icarus Verilog

Waveform analysis & debugging with GTKWave

⚙️ Logic Synthesis & Mapping

RTL → Gate-level mapping using Yosys

Flat vs Hierarchical synthesis

Timing-aware synthesis using Sky130 standard cells

⏱ Timing & Libraries

Understanding .lib files (TT, SS, FF)

Setup, hold, and timing arcs with OpenSTA

Effect of timing constraints on synthesis

🔄 Optimizations

Combinational optimizations → boolean simplification, dead logic removal

Sequential optimizations → retiming, removal of unused flops

Power–delay–area trade-offs with different coding styles

🧩 Simulation Mismatches & GLS

Gate-level simulation with back-annotated netlists

Debugging simulation-synthesis mismatches

Blocking vs Non-blocking pitfalls

🏭 RTL to GDSII Flow

Placement & routing with OpenROAD/OpenLane

Layout vs schematic (LVS) checks with Magic + Netgen

DRC, parasitic extraction, and timing closure

Tapeout preparation (Sky130 PDK signoff flow)

🧪 Lab Work Done

Verilog RTL Labs → designed good_mux, counters, flops with proper coding styles

Yosys Synthesis Labs → synthesized mux, flops, if/case constructs

Timing Labs → analyzed .lib, TT/SS/FF timing variations

Optimization Labs → experimented with combinational + sequential optimizations

GLS Labs → verified gate-level netlists and mismatches

RTL-GDS Flow Labs → ran OpenLane flow on synthesized blocks, viewed layouts in Magic/KLayout



📝 Projects & Contributions

RTL & GLS Verification → clean Verilog + gate-level validated designs

Synthesis Reports → timing, area, and power comparisons

Optimization Studies → coding styles impact on synthesis results

RTL-to-GDSII Demo → complete flow on Sky130 using OpenLane

📘 Index
# 🧠 RISC-V Reference SoC Tapeout Program – Week 6
### Open-Source ASIC Design using Sky130 PDK & OpenLANE

This repository documents the complete **Week 6** journey of the *RISC-V Reference SoC Tapeout Program* covering open-source EDA, Sky130 PDK, RTL-to-GDS flow, timing analysis, and routing.

---

## 📘 Index
- [Inception of Open-Source EDA, OpenLANE & Sky130 PDK](#inception-of-open-source-eda-openlane--sky130-pdk)
- [Chip Floorplanning & Library Cells](#chip-floorplanning--library-cells)
- [Library Cell Design & Ngspice Characterization](#library-cell-design--ngspice-characterization)
- [Timing Analysis & Clock Tree Synthesis](#timing-analysis--clock-tree-synthesis)
- [Routing & Design Rule Check](#routing--design-rule-check)

---

## Inception of Open-Source EDA, OpenLANE & Sky130 PDK
1. How to talk to computers  
2. Introduction to QFN-48 Package, chip, pads, core, die and IPs  
3. Introduction to RISC-V  
4. From Software Applications to Hardware  
5. Introduction to open-source digital ASIC design components  
6. Simplified RTL-to-GDS flow  
7. Introduction to OpenLANE and Strive chipsets  
8. Detailed ASIC design flow in OpenLANE  
9. OpenLANE directory structure  
10. Design preparation step  
11. Review files after design prep and run synthesis  
12. OpenLANE project Git link description  
13. Steps to characterize synthesis results  

---

## Chip Floorplanning & Library Cells
14. Utilization factor and aspect ratio  
15. Concept of pre-placed cells  
16. De-coupling capacitors  
17. Power planning  
18. Pin placement and logical cell placement blockage  
19. Run floorplan using OpenLANE  
20. Review floorplan files  
21. View floorplan layout in Magic  
22. Netlist binding and initial placement  
23. Optimize placement using wire-length and capacitance  
24. Final placement optimization  
25. Need for libraries and characterization  
26. Congestion-aware placement using RePlAce  
27. Inputs for cell design flow  
28. Circuit design step  
29. Layout design step  
30. Typical characterization flow  
31. Timing threshold definitions  
32. Propagation delay and transition time  

---

## Library Cell Design & Ngspice Characterization
33. IO placer revision  
34. SPICE deck creation for CMOS inverter  
35. SPICE simulation lab for CMOS inverter  
36. Switching threshold (Vm)  
37. Static and dynamic simulation of CMOS inverter  
38. Git clone vsdstdcelldesign lab steps  
39. Create active regions  
40. Formation of N-well and P-well  
41. Formation of gate terminal  
42. LDD formation  
43. Source-drain formation  
44. Local interconnect formation  
45. Higher-level metal formation  
46. Inverter layout and LEF using Magic  
47. Std cell layout & SPICE netlist extraction  
48. Final SPICE deck using Sky130 tech  
49. Characterize inverter using Sky130 model files  
50. Magic tool options and DRC rules  
51. Sky130 PDK introduction and lab download steps  
52. Load Sky130 tech-rules in Magic  
53. Fix poly.9 error in Sky130 tech-file  
54. Poly resistor spacing to diff and tap  
55. Describe DRC error as geometrical construct  
56. Fix missing or incorrect rules  

---

## Timing Analysis & Clock Tree Synthesis
57. Convert grid info to track info  
58. Convert Magic layout to std cell LEF  
59. Include new cell in synthesis  
60. Introduction to delay tables  
61. Delay table usage Part 1  
62. Delay table usage Part 2  
63. Configure synthesis settings to fix slack and include vsdinv  
64. Setup timing analysis and flip-flop setup time  
65. Clock jitter and uncertainty  
66. Configure OpenSTA for post-synth timing  
67. Optimize synthesis to reduce setup violations  
68. Basic timing ECO  
69. Clock tree routing using H-Tree algorithm  
70. Crosstalk and clock net shielding  
71. Run CTS using TritonCTS  
72. Verify CTS runs  
73. Setup timing with real clocks  
74. Hold timing with real clocks  
75. Analyze timing using OpenSTA with real clocks  
76. Execute OpenSTA with timing libs and CTS assignment  
77. Impact of bigger CTS buffers on setup and hold  

---

## Routing & Design Rule Check
78. Maze Routing – Lee’s Algorithm  
79. Lee’s Algorithm conclusion  
80. Design Rule Check  
81. Build Power Distribution Network  
82. Power straps to std cell power connections  
83. Global and detailed routing – TritonRoute configuration  
84. TritonRoute Feature 1 – Pre-processed route guides  
85. TritonRoute Feature 2 & 3 – Inter-guide and intra/inter-layer routing  
86. TritonRoute connectivity handling  
87. Final files post-route  

---

## 🧩 Suggested Repository Structure
