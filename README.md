**4-bit ALU with Control Unit (Mini Processor Concept)**

**📌 Overview**

 This project implements a 4-bit Arithmetic Logic Unit (ALU) integrated with a Control Unit, simulating the basic working of a mini processor using Verilog HDL.
 
 The design performs multiple operations based on control signals and demonstrates fundamental digital design concepts used in processors.
 
**🚀 Features**

 4-bit ALU design
 
 Control Unit for operation selection
 
 Sequential execution using clock
 
 Supports multiple arithmetic and logic operations
 
 Fully simulated using Vivado
 
**🛠️ Operations Supported**

**Select (sel)    Operation     Description**

   00              Addition       A + B
   
   01              Subtraction    A - B
   
   10              AND            A & B
   
   11              OR             A | B

**Inputs and Outputs**
**Inputs:**

 clk → Clock signal
 
 reset → Reset signal


 a[3:0] → 4-bit input A

 b[3:0] → 4-bit input B

**Outputs:**

 result[3:0] → ALU output
 
 cout → Carry output

 📊 **Waveform Output**
 
The simulation waveform shows correct operation transitions based on control signals.
<img width="1919" height="1016" alt="waveform" src="https://github.com/user-attachments/assets/44d24fac-32b8-44cd-98fd-2bde3ac58ff3" />

**🧪 Simulation Details**

 Tool Used: Xilinx Vivado
 
 Testbench: tb_mini_processor.v
 
**Inputs used:**

 A = 5

 B = 3

**✅ Output Observed:**

 ADD → 8 
 
 SUB → 2
 
 AND → 1
 
 OR → 7

**🎯 Learning Outcomes**

 Understanding of ALU design
 
 Control Unit implementation
 
 Module integration in Verilog
 
 Testbench creation and simulation
 
 Debugging X, Z states in simulation

**Author**

 Shiv Balaram N
 
 Electronics and Communication Engineering (ECE)

 Anna University
