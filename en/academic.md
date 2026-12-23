# Academic & Research

[English Top](../README_en.md)

---

## Affiliation & Research Base

- **Affiliation**: 3rd-year undergraduate student, Department of Electronic and Physical Systems, School of Fundamental Science and Engineering, Waseda University (Expected Graduation: 2028)
- **Laboratory**: Norimatsu Laboratory (Semiconductor-related research)

---

## Programming & Analysis Tools Learned in Coursework

| Category | Language / Tool | Duration | Key Learning & Coursework |
| :--- | :--- | :--- | :--- |
| **Programming** | C | 1 year | Basic syntax, pointers, structs, dynamic memory allocation, and fundamental algorithms and data structures (search, sort, etc.) |
| **Programming** | Python | 3 months | Basic syntax and hands-on implementation of machine learning algorithms |
| **Programming** | Java | 3 months | Basic syntax and object-oriented class design exercises |
| **Analysis & Circuit Design** | MATLAB | 6 months – 1 year | Introductory coursework and numerical analysis for class assignments |
| **Analysis & Circuit Design** | LTspice | 6 months – 1 year | Introductory coursework and circuit simulation for class assignments |

---

## Key Projects

### 1. LSI Architecture: 16-bit ALU Design & Verification
- **Technologies**: Verilog HDL, Icarus Verilog, Verilator, Yosys, LibreLane, Google Colab
- **Design Approach**: Designed a synchronous 16-bit ALU consisting of 8 operations, a 2-clock-cycle execution, and a 3-state FSM. Reduced circuit area by sharing a single 16-bit adder between addition and subtraction using two's complement representation, and implemented input holding registers to block input changes during processing.
- **Verification Results**: Built an automated self-checking testbench and verified all 28 test patterns—including basic operations, boundary values, shifts, and mid-operation resets—passed without error. Also executed the RTL-to-GDS synthesis flow using LibreLane and analyzed the resulting logs.

### 2. LSI Architecture: Edge AI Processor Architecture Study
- **Target Use Case**: Processor architecture design for ultra-low-latency, conversational AI wireless earbuds in the generative AI era.
- **Analysis**: Compared architectural metrics of RISC-V (e.g., RV32EC) and Arm Cortex-M33/M55, analyzing hybrid configurations with SIMD extensions and heterogeneous architectures under BLE Audio communication and power constraints. Organized power-latency trade-offs from multiple perspectives and defined the boundary between on-device edge processing and external offloading.

### 3. Solid-State Physics: Numerical Modeling of Energy Bands
- **Overview**: Calculated and modeled the 3D empty-lattice FCC energy band structure using Google Sheets and related tools, quantitatively organizing the relationship between crystal structure and physical properties.

---
