# SKY130 – Day 1: Inception of Open-Source EDA, OpenLANE and Sky130 PDK

## 1. Introduction

The first day of the Sky130 RTL-to-GDSII Physical Design Workshop focuses on understanding the fundamentals of semiconductor chip design, open-source Electronic Design Automation (EDA) tools, OpenLANE, and the Sky130 Process Design Kit (PDK).

The main objective of this session is to understand how a digital design progresses from Register Transfer Level (RTL) description to a physical layout that can be used for semiconductor manufacturing.

This session covers the basic structure of an integrated circuit, the complete ASIC design flow, the role of different EDA tools, OpenLANE architecture, design preparation, technology libraries, and the synthesis process.

### Objectives of Day 1

- Understand the basic structure of semiconductor chips.
- Learn the difference between a package, die, core, and pads.
- Understand System-on-Chip (SoC) architecture.
- Explore the open-source digital ASIC design ecosystem.
- Understand the complete RTL-to-GDSII flow.
- Learn about OpenLANE and the Sky130 PDK.
- Explore the OpenLANE directory structure.
- Understand design preparation and configuration.
- Learn how RTL synthesis works.
- Understand the role of standard-cell libraries.

---

# 2. Introduction to Semiconductor Chip Design

An Integrated Circuit (IC) is a collection of electronic components such as transistors, resistors, capacitors, and interconnections fabricated on a semiconductor substrate.

Modern integrated circuits contain millions or billions of transistors to perform complex operations.

Depending on their applications, ICs can be classified into:

1. Analog Integrated Circuits
2. Digital Integrated Circuits
3. Mixed-Signal Integrated Circuits
4. Application-Specific Integrated Circuits (ASICs)

### 2.1 What is an ASIC?

ASIC stands for Application-Specific Integrated Circuit.

It is a semiconductor chip designed and optimized to perform a particular application or a specific set of functions.

Unlike general-purpose processors, ASICs are designed for dedicated applications.

**Examples:**

- Mobile communication chips
- Image processing circuits
- Network processors
- Automotive control systems
- AI accelerators
- Digital signal processing units

<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 1 44 48 PM" src="https://github.com/user-attachments/assets/6638c4b8-8f6f-4fcd-8436-e2f8e35e3d24" />



# 3. Introduction to QFN-48 Package, Chip, Pads, Core and Die

Before understanding physical design, it is important to understand the physical structure of an integrated circuit.

An IC consists of different physical components that help the internal circuit communicate with external devices.

## 3.1 QFN-48 Package

QFN stands for Quad Flat No-Lead.

QFN-48 is a semiconductor packaging type containing 48 external electrical terminals arranged around the four sides of the package.

It is commonly used in compact electronic devices because of its small size and good electrical and thermal characteristics.

**Important characteristics:**

- No protruding leads.
- Compact package dimensions.
- External terminals are located underneath the package edges.
- Provides electrical connections between the IC and PCB.
- Exposed thermal pad may be provided for heat dissipation.

<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 1 42 25 PM" src="https://github.com/user-attachments/assets/41e9e6b0-587c-48cf-b4a8-00f9b50028ea" />


## 3.2 Chip

A chip is the integrated circuit containing the electronic components and functional blocks required to perform a specific operation.

It consists of transistors, logic gates, memory elements, and interconnections.

## 3.3 Pads

Pads are conductive metal regions that provide electrical connections between the internal chip circuitry and external package terminals.

They are used for:

- Power supply connections.
- Ground connections.
- Input signals.
- Output signals.
- Clock signals.

## 3.4 Core Area

The core is the main functional region of a digital ASIC.

It contains the standard cells and logic components that implement the required digital functionality.

The core includes:

- Combinational logic.
- Sequential logic.
- Standard cells.
- Internal signal connections.
- Clock-related structures.

## 3.5 Die Area

The die is the actual piece of semiconductor material containing the fabricated integrated circuit.

It includes the core region, I/O regions, and other physical structures required by the design.

### Difference Between Core, Die, Chip and Package

| Term | Description |
|---|---|
| Core | Main functional logic region |
| Die | Actual silicon area containing the circuit |
| Chip | Integrated circuit implemented on silicon |
| Package | Protective structure providing external connections |
| Pads | Electrical connection points between the chip and package |

---

# 4. Introduction to System-on-Chip (SoC) Design

A System-on-Chip integrates multiple electronic functional blocks into a single semiconductor chip.

Instead of using separate ICs for different operations, an SoC combines several components into one integrated solution.

### 4.1 Major Components of an SoC

**1. Processor**

The processor executes instructions and performs computational operations.

**2. Memory**

Memory stores program instructions and data required during execution.

Examples include SRAM, ROM, and other memory blocks.

**3. Bus Interconnect**

The bus interconnect provides communication between different functional blocks.

**4. Input/Output Interfaces**

I/O interfaces allow the SoC to communicate with external devices.

**5. Peripheral Controllers**

These controllers manage interfaces such as UART, SPI, I2C, and GPIO.

**6. Clock and Reset Circuits**

Clock circuits provide timing signals, while reset circuits initialize the system into a known state.

### 4.2 Advantages of SoC Design

- High integration.
- Reduced board-level component count.
- Smaller system size.
- Improved communication between internal blocks.
- Reduced interconnect complexity at the system level.
- Potential power and cost optimization.



---

# 5. Introduction to Open-Source Digital ASIC Design

Open-source EDA tools provide software environments for designing, synthesizing, implementing, and verifying integrated circuits.

They allow engineers and students to explore semiconductor design without depending entirely on expensive commercial EDA software.

The open-source digital ASIC ecosystem contains several tools that work together to implement the complete physical design flow.

### 5.1 Important Components of the Open-Source ASIC Flow

| Component | Description |
|---|---|
| RTL Design | Describes the functionality of digital hardware |
| Synthesis | Converts RTL into a gate-level netlist |
| Floorplanning | Defines the dimensions and arrangement of the core and die |
| Power Planning | Creates power and ground distribution structures |
| Placement | Places standard cells inside the core |
| CTS | Creates the clock distribution network |
| Routing | Connects the placed cells using metal layers |
| STA | Analyzes timing characteristics |
| DRC | Checks layout against manufacturing design rules |
| LVS | Compares the layout connectivity with the reference netlist |
| GDSII Generation | Produces the final physical layout database |

### 5.2 Role of the PDK

PDK stands for Process Design Kit.

A PDK provides the technology-specific information required to design and implement integrated circuits for a particular semiconductor manufacturing process.

A typical PDK contains:

- Technology information.
- Standard-cell libraries.
- Timing libraries.
- LEF files.
- SPICE models.
- Design rules.
- Layer information.
- Physical verification-related information.

The Sky130 PDK provides the technology information required for implementing designs using the SkyWater 130 nm process.

---

# 6. Simplified RTL-to-GDSII Design Flow

The RTL-to-GDSII flow is the process of converting a hardware description into a physical layout suitable for manufacturing.

It consists of several stages.


<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 1 47 02 PM" src="https://github.com/user-attachments/assets/428d75a7-ae27-4a20-af3f-d156128428ff" />

## 6.1 RTL Design

RTL stands for Register Transfer Level.

It describes the behavior and data flow of a digital circuit using hardware description languages such as Verilog and VHDL.

## 6.2 Logic Synthesis

Synthesis converts the RTL description into a gate-level netlist.

The synthesis tool performs:

- RTL elaboration.
- Logic optimization.
- Boolean optimization.
- Technology mapping.
- Standard-cell selection.

The resulting netlist contains standard-cell instances and their connections.

## 6.3 Floorplanning

Floorplanning defines the physical dimensions and arrangement of the design.

It determines:

- Core dimensions.
- Die dimensions.
- Aspect ratio.
- Core utilization.
- I/O placement.
- Macro placement.
- Power planning requirements.

## 6.4 Placement

Placement determines the physical locations of standard cells inside the core.

The objective is to achieve an efficient arrangement while considering:

- Timing requirements.
- Wirelength.
- Congestion.
- Area.
- Power.

## 6.5 Clock Tree Synthesis

Clock Tree Synthesis distributes the clock signal to sequential elements throughout the design.

The main objectives are:

- Minimize clock skew.
- Control clock latency.
- Maintain clock signal integrity.
- Ensure reliable clock distribution.

## 6.6 Routing

Routing creates physical metal connections between the standard cells, macros, and I/O pins.

Routing consists of:

- Global routing.
- Detailed routing.

The routing process must satisfy connectivity and design-rule requirements.

## 6.7 Physical Verification

Physical verification checks whether the generated layout satisfies the required design rules and connectivity requirements.

Important checks include:

**DRC – Design Rule Check**

Verifies whether the layout follows the manufacturing design rules.

**LVS – Layout Versus Schematic**

Checks whether the physical layout connectivity matches the reference circuit netlist.

## 6.8 GDSII Generation

GDSII is a standard file format used to represent the physical layout of an integrated circuit.

It contains information about:

- Geometrical shapes.
- Metal layers.
- Device structures.
- Layout hierarchy.
- Physical connections.

The final GDSII database is used in the semiconductor manufacturing process.



---

# 7. Introduction to OpenLANE

OpenLANE is an open-source automated RTL-to-GDSII implementation flow.

It combines several open-source EDA tools to automate the digital ASIC physical design process.

It supports the implementation of digital designs using technology information from supported PDKs, including Sky130.

### 7.1 Why OpenLANE?

OpenLANE provides an environment to understand and execute different stages of the digital ASIC implementation process.

Its main purposes include:

- RTL synthesis.
- Floorplanning.
- Power distribution network generation.
- Placement.
- Clock Tree Synthesis.
- Routing.
- Timing analysis.
- Physical verification.
- Layout generation.

### 7.2 OpenLANE Architecture

<img width="1600" height="900" alt="WhatsApp Image 2026-12-26 at 1 49 41 PM" src="https://github.com/user-attachments/assets/05628418-d1fa-4b98-87f6-425baaa42dde" />


OpenLANE integrates multiple tools, each responsible for a specific stage of the ASIC implementation flow.

| Tool | Main Function |
|---|---|
| Yosys | RTL synthesis |
| OpenROAD | Physical design implementation |
| OpenSTA | Static timing analysis |
| Magic | Layout editing and design-rule checking |
| Netgen | LVS comparison |
| KLayout | Layout visualization and inspection |
| Tcl | Flow scripting and automation |

### 7.3 OpenLANE Interactive Mode

OpenLANE supports an interactive mode that allows users to execute individual flow commands.

This is useful for understanding each implementation stage separately.

Command:

```bash
./flow.tcl -interactive
```

After executing this command, the OpenLANE interactive environment is launched.

It displays the OpenLANE banner and provides a prompt where design-related commands can be entered.

---

# 8. Introduction to OpenLANE and Strive Chipsets

The workshop introduces the OpenLANE flow and its application in open-source ASIC design.

The Strive chipsets are associated with open-source silicon design efforts and demonstrate the practical use of open-source hardware implementation methodologies.

The study of these designs helps understand how RTL descriptions, technology libraries, and physical design tools work together to create a complete chip implementation.

### Key Learning Points

- Understanding open-source ASIC implementation.
- Learning automated physical design.
- Exploring the relationship between RTL and physical layout.
- Understanding the role of technology libraries.
- Learning how different EDA tools interact within an implementation flow.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/796fa546-067c-40fa-ae3a-d2074c568d57" />


---

# 9. OpenLANE Directory Structure in Detail

Understanding the OpenLANE directory structure is important before running any design.

The OpenLANE project contains directories and files required for design configuration, flow execution, scripts, documentation, and technology integration.

### 9.1 Exploring the OpenLANE Directory

The following Linux commands were used to explore the OpenLANE directory.

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane
```

List the available files and directories:

```bash
ls
```

To display detailed information:

```bash
ls -ltr
```
<img width="959" height="532" alt="day1 2 1" src="https://github.com/user-attachments/assets/c94066b6-0308-4add-b646-18af7425e01c" />


### 9.2 Important Directories and Files

| Name | Description |
|---|---|
| `designs/` | Contains individual design directories |
| `configuration/` | Contains configuration files for different stages |
| `scripts/` | Contains flow execution scripts |
| `docs/` | Contains documentation |
| `docker_build/` | Contains Docker-related build resources |
| `flow.tcl` | Main flow execution script |
| `config.py` | Configuration-related Python file |
| `Makefile` | Contains build and execution targets |
| `README.md` | Project documentation |
| `LICENSE` | License information |

### 9.3 Exploring Configuration Files

Move into the configuration directory:

```bash
cd configuration/
```

List the files:

```bash
ls -ltr
```

The following configuration files were observed:

```text
synthesis.tcl
routing.tcl
placement.tcl
lvs.tcl
general.tcl
floorplan.tcl
cts.tcl
```

### 9.4 Purpose of Important Configuration Files

**synthesis.tcl**

Contains configuration and commands related to logic synthesis.

**floorplan.tcl**

Contains configuration for the floorplanning stage.

**placement.tcl**

Contains placement-related configuration.

**cts.tcl**

Contains clock tree synthesis configuration.

**routing.tcl**

Contains routing-related configuration.

**lvs.tcl**

Contains configuration associated with layout-versus-schematic verification.

**general.tcl**

Contains general flow configuration parameters.

Understanding these files helps engineers identify where different stages of the OpenLANE flow are configured.

---

# 10. Design Preparation Steps

Design preparation is one of the initial stages of the OpenLANE implementation process.

Before running synthesis, the design must be configured and the required technology information must be loaded.

During preparation, OpenLANE identifies the design files, timing constraints, technology libraries, and other required information.

### 10.1 Selecting the Design

In this workshop, the design used for the practical implementation is PicoRV32A.

PicoRV32A is a RISC-V-based processor design.

The design name is specified in the configuration file.

### 10.2 Design Configuration File

The configuration file contains important parameters required for the implementation flow.

The following configuration was observed in the workshop:

```tcl
# Design

set ::env(DESIGN_NAME) "picorv32a"

set ::env(VERILOG_FILES) \
"./designs/picorv32a/src/picorv32a.v"

set ::env(SDC_FILE) \
"./designs/picorv32a/src/picorv32a.sdc"

set ::env(CLOCK_PERIOD) "5.000"

set ::env(CLOCK_PORT) "clk"

set ::env(CLOCK_NET) $::env(CLOCK_PORT)
```

### 10.3 Explanation of Configuration Parameters

**DESIGN_NAME**

Specifies the name of the design being implemented.

Here, the design name is `picorv32a`.

**VERILOG_FILES**

Specifies the location of the Verilog RTL source file.

The synthesis process uses this file to understand the hardware functionality.

**SDC_FILE**

SDC stands for Synopsys Design Constraints.

It specifies timing-related information required for implementation and timing analysis.

**CLOCK_PERIOD**

Defines the target clock period.

In the captured configuration:

```tcl
set ::env(CLOCK_PERIOD) "5.000"
```

The clock period is 5 ns.

This is the target frequency corresponding to the specified clock period, not a measured operating frequency.

**CLOCK_PORT**

Specifies the clock input port of the design.

Here, the clock port is `clk`.

**CLOCK_NET**

Specifies the clock network name used in the flow.

<img width="959" height="539" alt="pdday1 3" src="https://github.com/user-attachments/assets/a04aa41e-120d-4614-af22-4100ea6bf227" />


---

# 11. Design Preparation Using OpenLANE

After configuring the design, the next step is to prepare it using the OpenLANE interactive environment.

### Step 1: Launch OpenLANE

From the OpenLANE project directory:

```bash
./flow.tcl -interactive
```

This launches the interactive OpenLANE environment.

**OpenLane Launch**

<img width="955" height="538" alt="pdday1 1" src="https://github.com/user-attachments/assets/7d88c81e-2fd0-4432-a8fd-cd50857b0f83" />

<img width="956" height="539" alt="pdday1 2" src="https://github.com/user-attachments/assets/e42fe47c-4f0f-4e33-9da1-8762141cb447" />




### Step 2: Load the Required Design

Enter the following command:

```tcl
prep -design picorv32a
```

The `prep` command prepares the selected design for the implementation flow.

### Step 3: Observe the Preparation Output

During design preparation, OpenLANE performs several operations.

**1. Loading Design Configuration**

The flow loads the configuration parameters associated with the selected design.

**2. Loading Technology Information**

The required technology-related files are identified.

**3. Extracting Metal Layer Information**

The available routing metal layers are extracted from the technology files.

**4. Merging LEF Files**

The required LEF information is combined to prepare the physical library information.

**5. Trimming the Library**

The library information is processed for use in the implementation flow.

**6. Generating Exclusion Lists**

The flow generates the required exclusion information.

**7. Storing Configuration**

The configuration information is stored for subsequent implementation stages.

### 11.1 Understanding LEF Files

LEF stands for Library Exchange Format.

LEF files contain physical information about standard cells and technology layers.

They are used by physical design tools to understand the physical characteristics of cells and routing layers.

There are two important types:

**Technology LEF**

Contains technology-related physical information such as:

- Metal layer definitions.
- Routing directions.
- Layer widths.
- Spacing rules.
- Via definitions.

**Cell LEF**

Contains physical information about standard cells, including:

- Cell dimensions.
- Pin locations.
- Pin shapes.
- Physical obstructions.

### 11.2 Metal Layers in Sky130

The preparation output displayed six available metal layers:

```text
li1
met1
met2
met3
met4
met5
```

These layers are used for different physical interconnections within the design.

The availability of multiple metal layers helps the routing process connect different circuit elements.

### 11.3 LEF Merging Output

The terminal output showed the LEF merging process.

Some of the observed messages included:

```text
[INFO]: Merging LEF Files...
mergeLef.py : Merging LEFs

[INFO]: Trimming Library...
[INFO]: Generating Exclude List...
[INFO]: Storing configs into config.tcl ...
[INFO]: Preparation complete
```

The preparation output indicates that the design preparation stage reached its completion message.

<img width="959" height="537" alt="pdday1 2 2" src="https://github.com/user-attachments/assets/8aff804d-9293-431d-91d3-0f0e07567c83" />



---

# 12. Understanding Sky130 Standard-Cell Libraries

A standard-cell library is a collection of pre-designed and characterized logic cells used during digital ASIC implementation.

These cells are used by synthesis and physical design tools to implement the required digital functionality.

The Sky130 PDK provides different standard-cell libraries.

One of the libraries used in the workshop is:

`sky130_fd_sc_hd`

Here:

- `sky130` identifies the SkyWater 130 nm technology.
- `fd` refers to the foundational digital library.
- `sc` refers to standard cells.
- `hd` identifies the high-density library variant.

### 12.1 Examples of Standard Cells

The following standard-cell names were observed in the terminal output:

| Standard Cell | Function |
|---|---|
| `sky130_fd_sc_hd__and2_2` | Two-input AND gate |
| `sky130_fd_sc_hd__or2_2` | Two-input OR gate |
| `sky130_fd_sc_hd__buf_1` | Buffer |
| `sky130_fd_sc_hd__inv_2` | Inverter |
| `sky130_fd_sc_hd__mux2_1` | Two-input multiplexer |
| `sky130_fd_sc_hd__nand2_2` | Two-input NAND gate |
| `sky130_fd_sc_hd__nor2_2` | Two-input NOR gate |

### 12.2 Why Standard Cells Are Required

Standard cells provide reusable and characterized implementations of digital logic functions.

Instead of designing every transistor-level circuit individually, synthesis tools select suitable cells from the available technology library.

For example, the RTL expression:

```verilog
assign Y = A & B;
```

can be implemented using a suitable two-input AND standard cell.

### 12.3 Importance of Standard-Cell Selection

Standard-cell selection affects:

- Area.
- Timing.
- Power consumption.
- Signal drive strength.
- Placement density.
- Routing requirements.

Therefore, standard-cell libraries play an important role in the overall ASIC implementation process.

---

# 13. Introduction to RTL Synthesis

Synthesis is the process of converting RTL code into a gate-level representation using the cells available in the target technology library.

It acts as the bridge between logical hardware design and physical implementation.

### 13.1 Main Objectives of Synthesis

- Convert RTL into a gate-level netlist.
- Optimize the digital logic.
- Remove redundant logic.
- Perform technology mapping.
- Select suitable standard cells.
- Meet the specified design constraints as far as possible.

### 13.2 Stages of Synthesis

**1. RTL Elaboration**

The synthesis tool reads and interprets the RTL design.

It resolves module hierarchy, parameters, and signal connections.

**2. Logic Optimization**

The logic is simplified to reduce unnecessary hardware.

**3. Boolean Optimization**

Boolean expressions are optimized to obtain efficient logic implementations.

**4. Technology Mapping**

The optimized logic is mapped to standard cells available in the selected technology library.

**5. Netlist Generation**

The final result is a gate-level netlist describing the interconnected standard cells.

### 13.3 Running Synthesis in OpenLANE

After launching OpenLANE and preparing the design, synthesis can be started using:

```tcl
run_synthesis
```

This command initiates the synthesis stage for the selected design.

### 13.4 Understanding Synthesis Statistics

Synthesis statistics provide information about the cells used to implement the design.

The terminal output displays standard-cell names and their corresponding instance counts.

Examples include:

```text
sky130_fd_sc_hd__and2_2
sky130_fd_sc_hd__or2_2
sky130_fd_sc_hd__buf_1
sky130_fd_sc_hd__inv_2
sky130_fd_sc_hd__mux2_1
sky130_fd_sc_hd__nand2_2
sky130_fd_sc_hd__nor2_2
```

These statistics help understand the gate-level implementation of the RTL design.

<img width="959" height="539" alt="pdday1 2 3syn" src="https://github.com/user-attachments/assets/d04a7d6b-2055-42a6-a2d7-9ed2e6959a1c" />


### 13.5 Why Synthesis Statistics Matter

Synthesis statistics are useful for analyzing the hardware implementation.

They provide information about:

- Number of standard-cell instances.
- Types of logic gates used.
- Cell distribution.
- Estimated cell area.
- Logic complexity.

The synthesized netlist is used as an input to subsequent physical design stages.

---

# 14. Steps to Characterize the Synthesized Design

Characterization of the synthesized design involves examining the resulting gate-level implementation and its reported characteristics.

The main objective is to understand how the original RTL design has been translated into standard-cell instances.

### Important Parameters to Observe

**1. Cell Count**

Represents the number of standard-cell instances used in the synthesized design.

**2. Cell Area**

Represents the total area occupied by the mapped standard cells.

**3. Logic Cell Distribution**

Shows the different types of cells used in the design.

**4. Timing Information**

Provides information about the timing characteristics of the synthesized design.

**5. Netlist Structure**

Shows how different standard cells are connected to implement the original RTL functionality.

### Importance of Synthesis Characterization

Synthesis characterization helps designers understand the quality of the mapped implementation.

It also provides an initial basis for evaluating area and timing before proceeding to physical design.

---

# 15. Important Linux Commands Used During the Workshop

The following commands are useful when working with the OpenLANE environment.

| Command | Purpose |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `ls -ltr` | Lists files with detailed information, sorted by modification time |
| `cd directory_name` | Changes the current directory |
| `cd ..` | Moves to the parent directory |
| `mkdir images` | Creates an images directory |
| `cat filename` | Displays file contents |
| `less filename` | Opens a file for page-by-page viewing |
| `grep pattern filename` | Searches for a particular pattern |
| `./flow.tcl -interactive` | Launches OpenLANE interactive mode |

### Commands Executed During Design Preparation

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane

ls

cd configuration

ls -ltr
```

To launch OpenLANE:

```bash
cd ~/Desktop/work/tools/openlane_working_dir/openlane

./flow.tcl -interactive
```

Inside OpenLANE:

```tcl
prep -design picorv32a

run_synthesis
```

---

# 16. Practical Workflow Summary

The following sequence summarizes the practical activities performed during Day 1.

| Step | Activity | Description |
|---|---|---|
| 1 | OpenLANE Directory Exploration | Explored the project structure |
| 2 | Configuration Exploration | Examined Tcl configuration files |
| 3 | Design Identification | Selected PicoRV32A |
| 4 | Design Configuration | Reviewed RTL, SDC and clock parameters |
| 5 | OpenLANE Launch | Started interactive mode |
| 6 | Design Preparation | Executed the preparation command |
| 7 | Technology Information | Observed available metal layers |
| 8 | LEF Processing | Observed the LEF merging process |
| 9 | Library Exploration | Examined Sky130 standard-cell names |
| 10 | Synthesis | Studied the RTL-to-gate-level conversion process |

---

# 17. Key Technical Concepts Learned

| Concept | Learning |
|---|---|
| ASIC | Application-specific integrated circuit |
| SoC | Integration of multiple functional blocks on one chip |
| RTL | Register Transfer Level hardware description |
| PDK | Process Design Kit |
| EDA | Electronic Design Automation |
| LEF | Library Exchange Format |
| SDC | Synopsys Design Constraints |
| Netlist | Representation of interconnected logic cells |
| Synthesis | Conversion of RTL into a gate-level netlist |
| Floorplanning | Initial physical organization of a chip |
| Placement | Physical positioning of standard cells |
| CTS | Clock Tree Synthesis |
| Routing | Creation of physical interconnections |
| DRC | Design Rule Check |
| LVS | Layout Versus Schematic |
| GDSII | Physical layout database format |

---

# 18. Day 1 – Learning Outcomes

After completing the Day 1 workshop, I gained an understanding of the fundamental concepts involved in open-source digital ASIC design.

The major learning outcomes include:

1. Understood the physical structure of an integrated circuit, including the package, chip, die, pads, and core.
2. Learned the basic architecture and components of a System-on-Chip.
3. Understood the different stages involved in the RTL-to-GDSII implementation flow.
4. Explored the open-source EDA ecosystem and its importance in semiconductor design.
5. Learned about OpenLANE and its role in automated ASIC implementation.
6. Explored the OpenLANE project directory and its configuration files.
7. Understood the importance of RTL, SDC, and technology configuration files.
8. Learned the design preparation process using the OpenLANE interactive environment.
9. Observed the Sky130 technology LEF and standard-cell library information.
10. Understood the basic synthesis process and standard-cell mapping.
11. Learned how to work with Linux commands and Tcl commands in the ASIC design environment.

---

# 19. Conclusion

Day 1 established the foundation for understanding the open-source digital ASIC design and physical implementation process.

The session started with the fundamentals of semiconductor chip structure and SoC architecture, followed by an introduction to open-source EDA tools, OpenLANE, and the Sky130 PDK.

The practical activities provided exposure to the OpenLANE directory structure, design configuration, technology file preparation, LEF processing, and the synthesis workflow using the PicoRV32A design.

Understanding these fundamentals is essential before moving into advanced physical design stages such as floorplanning, placement, clock tree synthesis, routing, and physical verification.

This session provided a strong starting point for my hands-on learning journey in RTL-to-GDSII implementation using open-source EDA tools.

---

## Tools and Technologies

- **Operating System:** Ubuntu Linux
- **Physical Design Flow:** OpenLANE
- **Technology:** Sky130 PDK
- **RTL Language:** Verilog
- **Synthesis Tool:** Yosys
- **Physical Design Tool:** OpenROAD
- **Scripting Language:** Tcl
- **Design Used:** PicoRV32A

## Workshop Information

**Workshop:** Sky130 RTL-to-GDSII Physical Design Workshop


