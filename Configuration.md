## Table of Content:
 1. [Configuring PoC on a Local System](#1-configuring-poc-on-a-local-system)  
 	1.1 Xilinx ISE  
 	1.2 Xilinx LabTools  
 	1.3 Xilinx Vivado  
 	1.4 Xilinx Hardware Server  
 	1.5 Mentor Graphics QuestaSim  
 	1.6 GHDL  
 	1.7 GTKwave 
 2. [Creating PoC's my_config and my_project Files](#2-creating-pocs-my-config-and-my-project-files)

------

> All Windows command line instructions are intended for **Windows PowerShell**, if not marked otherwise. So executing the following instructions in Windows Command Prompt (`cmd.exe`) won't function or result in errors! PowerShell is shipped with Windows since Vista. See the [requirements](Requirements) wiki page on where to download or update PowerShell.

## 1. Configuring PoC on a Local System

To run PoC's automated testbenches or use the netlist compilaltion scripts of PoC, it's required to configure a synthesis and simulation tool chain.

    cd <ProjectRoot>
    cd lib\PoC\
    .\poc.ps1 --configure



#### 1.1 Xilinx ISE

#### 1.2 Xilinx LabTools

#### 1.3 Xilinx Vivado

#### 1.4 Xilinx Hardware Server

#### 1.5 Mentor Graphics QuestaSim

#### 1.6 GHDL

#### 1.7 GTKwave

## 2. Creating PoC's my_config and my_project Files

The PoC-Library needs two VHDL files for it's configuration. These files are used to determine the most
suitable implementation depending on the provided platform information. These files are also used to select
appropiate work arounds.

 1. The **my_config** file can be easily created from a template file provided by PoC in
    `<PoCRoot>/src/common/my_config.vhdl.template`.

    The file should to be copyed into a projects source directory and rename into `my_config.vhdl`. This file
    can be included into version control systems and shared with other systems. my_config.vhdl defines three global constants, which need to be adjusted:

        constant MY_BOARD   : string   := "CHANGE THIS"; -- e.g. Custom, ML505, KC705, Atlys
        constant MY_DEVICE  : string   := "CHANGE THIS"; -- e.g. None, XC5VLX50T-1FF1136, EP2SGX90FF1508C3
        constant MY_VERBOSE : boolean  := FALSE;         -- activate detailed report statements in functions and procedures

    The easiest way is to define a board name and set `MY_DEVICE` to `None`. So the device name is infered
    from the board information stored in `<PoCRoot>/src/common.board.vhdl`. If the requested board is not known
    to PoC or it's custom made, then set `MY_BOARD` to `Custom` and `MY_DEVICE` to the full FPGA device string.

    ##### Example 1: A "Stratix II GX Audio Video Development Kit" board:

        constant MY_BOARD  : string	:= "S2GXAV";  -- Stratix II GX Audio Video Development Kit
        constant MY_DEVICE : string	:= "None";    -- infer from MY_BOARD

    ##### Example 2: A custom made Spartan-6 LX45 board:

        constant MY_BOARD  : string	:= "Custom";
        constant MY_DEVICE : string	:= "XC6SLX45-3CSG324";

 2. The **my_project** file can also be created from a template provided by PoC in
    `<PoCRoot>/src/common/my_project.vhdl.template`.
    
    The file should to be copyed into a projects source directory and rename into `my_project.vhdl`. This
    file **must not** be included into version control systems - it's private to a host computer.
    my_project.vhdl defines two global constants, which need to be adjusted:

        constant MY_PROJECT_DIR       : string  := "CHANGE THIS";   -- e.g. "d:/vhdl/myproject/", "/home/me/projects/myproject/"
	    constant MY_OPERATING_SYSTEM  : string  := "CHANGE THIS";   -- e.g. "WINDOWS", "LINUX"

    ##### Example 1: A Windows System:

        constant MY_PROJECT_DIR       : string  := "D:/git/GitHub/PoC/";
	    constant MY_OPERATING_SYSTEM  : string  := "WINDOWS";

    ##### Example 2: A Debian System:

        constant MY_PROJECT_DIR       : string  := "/home/lehmann/git/GitHub/PoC/";
	    constant MY_OPERATING_SYSTEM  : string  := "LINUX";


## See also

 - [Download](Download)
 - [Requirements](Requirements)
 - [Integration](Integration)
 - [Change Log](Changes)

