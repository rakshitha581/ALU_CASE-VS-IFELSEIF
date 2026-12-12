# Comparative Study of 32-Bit ALU Implementations Using Case and If-Else Constructs

## Aim: 
Write a Verilog code for 32 32-bit ALU supporting four logical and four arithmetic operations, use case statement and if statement for ALU behavioral modeling. 

To verify the Functionality using Test Bench 

Synthesize and compare the results using if and case statements 

Identify Critical Path and constraints

## Tool Required: 
 Functional Simulation: Incisive Simulator (ncvlog, ncelab, ncsim) 

 Synthesis: Genus 

## Design Information and Block Diagram: 
The ALU will take in two 32-bit values and a control line. An Arithmetic unit does the following tasks like addition, subtraction, multiplication and logical operations. As the input is given in 32-bit, we get a 32-bit output. The arithmetic will show only one output at a time, so a selector is necessary to select one of the operators. 

 <img width="668" height="344" alt="image" src="https://github.com/user-attachments/assets/b5f95c0d-1fd6-4c3c-9a35-11eb9c86cba3" />

#### Figure No 1: Block Diagram of 32 Bit ALU 

## Creating a Workspace:
Create a folder in your name (Note: Give the folder name without any spaces) and create a new sub-directory named Exp4 or alu_bl_model for the design. Then, open a terminal from the Sub-Directory.

## Creating Source Codes
In the Terminal window, type gedit <filename>.v (ex: gedit alu_case.v).

A Blank Document opens up into which the following source code can be typed.

(Note: File name should be with HDL Extension)

To verify the Functionality using the Test Bench

#### Source Code – Using Case Statement :
```
module alu_case (
    output reg [31:0] y,
    input  [31:0] a,
    input  [31:0] b,
    input  [2:0]  f
);

always @(*) begin
    case (f)
        3'b000: y = a & b;        // AND Operation
        3'b001: y = a | b;        // OR Operation
        3'b010: y = ~(a & b);     // NAND Operation
        3'b011: y = ~(a | b);     // NOR Operation
        3'b100: y = a ^ b;        // XOR Operation
        3'b101: y = a + b;        // Addition
        3'b110: y = a - b;        // Subtraction
        3'b111: y = a * b;        // Multiplication
        default: y = 32'bx;
    endcase
end

endmodule
```

Use the Save option or Ctrl+S to save the code, or click on the save option from the top-right corner and close the text file.

#### Creating a Test Bench:
Similarly, create your test bench using gedit <filename_tb>.v to open a new blank document (alu_case_tb.v).

#### Test Bench :
```
module alu_case_tb;

    reg  [31:0] a;
    reg  [31:0] b;
    reg  [2:0]  f;
    wire [31:0] y;

    alu_case dut (
        .y(y),
        .a(a),
        .b(b),
        .f(f)
    );

    initial begin
        a = 32'h00000000;
        b = 32'h00110001;

        #10 f = 3'b000;
        #10 f = 3'b001;
        #10 f = 3'b010;
        #10 f = 3'b011;
        #10 f = 3'b100;
        #10 f = 3'b101;
        #10 f = 3'b110;
        #10 f = 3'b111;
    end

    initial begin
        #100 $finish;
    end

endmodule
```
Use the Save option or Ctrl+S to save the code, or click on the save option from the top-right corner and close the text file.

#### Source Code - Using If Statement :
```
module alu_ifelseif (
    output reg [31:0] y,
    input  [31:0] a,
    input  [31:0] b,
    input  [2:0]  f
);

always @(*) begin
    if (f == 3'b000)
        y = a & b;          // AND Operation

    else if (f == 3'b001)
        y = a | b;          // OR Operation

    else if (f == 3'b010)
        y = ~(a & b);       // NAND Operation

    else if (f == 3'b011)
        y = ~(a | b);       // NOR Operation

    else if (f == 3'b100)
        y = a ^ b;          // XOR Operation

    else if (f == 3'b101)
        y = a + b;          // Addition

    else if (f == 3'b110)
        y = a - b;          // Subtraction

    else if (f == 3'b111)
        y = a * b;          // Multiplication

    else
        y = 32'bx;

end

endmodule
```

#### Test Bench :
```
module alu_ifelseif_tb;

    reg  [31:0] a;
    reg  [31:0] b;
    reg  [2:0]  f;
    wire [31:0] y;

    alu_ifelseif dut (
        .y(y),
        .a(a),
        .b(b),
        .f(f)
    );

    initial begin
        a = 32'h00000000;
        b = 32'h00110001;

        #10 f = 3'b000;
        #10 f = 3'b001;
        #10 f = 3'b010;
        #10 f = 3'b011;
        #10 f = 3'b100;
        #10 f = 3'b101;
        #10 f = 3'b110;
        #10 f = 3'b111;
    end

    initial begin
        #100 $finish;
    end

endmodule
```

Functional Simulation for each design

Invoke the cadence environment by typing the commands below

tcsh (Invokes C-Shell)

source /cadence/install/cshrc (mention the path of the tools)

(The path of cshrc could vary depending on the installation destination)

After this, you can see the window like below
<img width="1920" height="1200" alt="Screenshot 2026-10-16 162402" src="https://github.com/user-attachments/assets/0df79fc6-d44f-455a-9025-6d04a571b46f" />


To Launch the Simulation tool

•linux:/> nclaunch -new& // “-new” option is used for invoking NCVERILOG for the first time for any design

or

•linux:/> nclaunch& // On subsequent calls to NCVERILOG

It will invoke the nclaunch window for functional simulation. We can compile, elaborate and simulate it using Multiple Steps.

Setting Multi-step simulation
<img width="1920" height="1200" alt="Screenshot 2026-10-23 103714" src="https://github.com/user-attachments/assets/689d6046-4d7f-4121-99f8-89988da0b692" />


Select Multiple Step and then select “Create cds.lib File” as shown in the figure below

Click the .cds.lib file and save the file by clicking on the Save option

Fcds.lib file Creation

Save .lib file and select the correct option for cds.lib file format based on the HDL Language and Libraries used.

Select “Don’t include any libraries (verilog design)” from “New cds.lib file” and click on “OK” as in the figure below.

We are simulating a verilog design without using any libraries

Click “OK” in the “nclaunch: Open Design Directory” window, as shown in the figure below
<img width="1920" height="1200" alt="Screenshot 2026-10-23 104015" src="https://github.com/user-attachments/assets/6ad209aa-308c-42ff-89fe-643f457688e0" />


#### Fig 2: Selection of Don’t include any libraries
An ‘NCLaunch window’ appears as shown in the figure below

Left side, you can see the HDL files. The right side of the window has Worklib and snapshots directories listed.

Worklib is the directory where all the compiled codes are stored, while Snapshot will have the output of elaboration, which in turn goes for simulation.

To perform the function simulation, the following three steps are involved: Compilation, Elaboration and Simulation.

#### Fig 3: Nclaunch Window
<img width="1920" height="1200" alt="Screenshot 2026-10-23 104204" src="https://github.com/user-attachments/assets/e2c97fbf-5c61-407f-b350-d235d98701d5" />

#### Step 1: Compilation:
– Process to check the correct Verilog language syntax and usage

Inputs: Supplied are Verilog design and test bench codes

Outputs: Compiled database created in mapped library if successful, generates report else error reported in log file

#####  Steps for compilation:
	Create work/library directory (most of the latest simulation tools creates automatically)
 
	Map the work to library created (most of the latest simulation tools creates automatically)
 
 Run the compile command with compile options
 
i.e Cadence IES command for compile: ncverilog +access+rwc -compile filename.v

Left side select the file and in Tools: launch verilog compiler with current selection will get enable. Click it to compile the code

Worklib is the directory where all the compiled codes are stored while Snapshot will have output of elaboration which in turn goes for simulation
<img width="1600" height="900" alt="WhatsApp Image 2026-11-11 at 12 42 44 PM" src="https://github.com/user-attachments/assets/a3897908-62a4-44b7-b1a2-73fb59d714fc" />


#### Fig 4: Compiled database in WorkLib
After compilation, it will come under worklib. You can see on the right side window

select the test bench and compile it. It will come under Worklib. Under Worklib, you can see the module and test bench.

The cds.lib file is an ASCII text file. It defines which libraries are accessible and where they are located. It contains statements that map logical library names to their physical directory paths. For this Design, you will define a library called “worklib”

#### Step 2: Elaboration:
To check the port connections in a hierarchical design

Inputs: Top-level design/test bench Verilog codes

Outputs: Elaborate database updated in the mapped library if successful, generates a report, else error reported in the log file

#####  Steps for elaboration

– Run the elaboration command with elaborate options

1.It builds the module hierarchy

2. Binds modules to module instances
   
3.Computes parameter values

4. Checks for hierarchical name conflicts
   
5.It also establishes net connectivity and prepares all of this for simulation

After elaboration, the file will come under snapshot. Select the test bench and simulate it.

#### Fig 5: Elaboration Launch Option

#### Step 3: Simulation:
– Simulate with the given test vectors over a period of time to observe the output behaviour.

Inputs: Compiled and Elaborated top-level module name

Outputs: Simulation log file, waveforms for debugging

Simulations allow dumping design and test bench signals into a waveform

Steps for simulation – Run the simulation command with simulator options

#### Fig 6: Design Browser window for simulation
<img width="1600" height="900" alt="WhatsApp Image 2026-11-11 at 12 42 44 PM (1)" src="https://github.com/user-attachments/assets/2be8b933-41d7-4971-a700-c96b8ef99847" />

#### Fig 7: Simulation Waveform Window
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6452b548-f424-4e79-a979-8ec648c0d9e5" />

<img width="1600" height="900" alt="WhatsApp Image 2026-11-11 at 12 42 44 PM (3)" src="https://github.com/user-attachments/assets/9829b7f9-4770-42d2-bd13-70d1e3e765f8" />

Synthesis requires three files as follows,

◦ Liberty Files (.lib)

◦ Verilog/VHDL Files (.v or .vhdl or .vhd)

##### Performing Synthesis

##### Synthesize Design

Run the synthesis Process one time for each code and make sure the output File names are changed accordingly

The Liberty files are present in the library path,

• The Available technology nodes are 180nm,90nm and 45nm.

• The tool used for Synthesis is “Genus”. Hence, type “genus -gui” to open the tool.

• Genus Script file with .tcl file Extension commands are executed one by one to synthesize the netlist. Or use source run.tcl command in the terminal window to view the netlist, and a log file will be created in the working folder.

#### Fig 8: Synthesis RTL Schematic using case and ifelseif construct
<img width="1600" height="900" alt="WhatsApp Image 2026-11-11 at 12 42 44 PM (2)" src="https://github.com/user-attachments/assets/9ad95b7a-b3eb-49dd-8d6e-7debc446f6ad" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/e4937e46-1957-4768-8447-93fa7dcb0f96" />

#### Fig 9: Area report of case and ifelseif construct
if:
<img width="1892" height="562" alt="image" src="https://github.com/user-attachments/assets/33f6100c-adc2-4082-84c7-8b532247fcf2" />
case:
<img width="1890" height="617" alt="image" src="https://github.com/user-attachments/assets/3268a810-ecb6-4395-a566-7a328c986dff" />

#### Fig 10: Power Report of case and ifelseif construct
if:
<img width="1895" height="636" alt="image" src="https://github.com/user-attachments/assets/e0815f8b-5f30-43ec-9d14-c962a214e898" />

case:
<img width="1905" height="567" alt="image" src="https://github.com/user-attachments/assets/97255793-f2be-45e3-8d4a-d753c82687b2" />

#### Fig 11: Timing Report of case and ifelseif construct
if:
<img width="1902" height="837" alt="image" src="https://github.com/user-attachments/assets/4e01e905-9064-4151-911b-58ebd14ab6fc" />
case:
<img width="1902" height="927" alt="image" src="https://github.com/user-attachments/assets/a1ef66ef-94d9-4f6b-8b71-e1dc9ca11fd2" />




## Result
The 32-bit ALU implemented using behavioural case statements and if–elseif constructs was successfully verified under Cadence Incisive (ncvlog/ncsim) for all tested input vectors. Both implementations were functionally correct and synthesizable. Synthesis using Cadence Genus generated gate-level netlists along with area, timing, and power reports. A comparative analysis showed that both implementations produced identical functional outputs and the same area, power, and timing values. This indicates that the synthesis tool optimized both behavioural descriptions into equivalent hardware structures. Therefore, both implementations demonstrated similar hardware performance and efficiency.
