## Table of Content:
 1. [Adding the library and it's dependencies as git submodules](#)
 2. [Configuring PoC on a local system](#)
 3. [Compiling shipped Xilinx IPCores (*.xco files) to netlists](#)

------

> All Windows command line instructions are intended for **Windows PowerShell**, if not marked otherwise. So executing the following instructions in Windows Command Prompt (`cmd.exe`) won't function or result in errors! PowerShell is shipped with Windows since Vista. See the [requirements](Requirements) wiki page on where to download or update PowerShell.


### 1. Adding the library and it's dependencies as git submodules

The following command line instructions will create a library folder `/lib` and clone all depenencies
as git [submodules][git_submod] into subfolders.

    cd <ProjectRoot>
    gitsubmodule "PoC" "" "PoC-Library"
    mkdir lib -ErrorAction SilentlyContinue; cd lib
    git submodule add git@github.com:VLSI-EDA/PoC.git PoC
    cd PoC
    git remote rename origin github
    cd ..\..
    git add .gitmodules lib\PoC
    git commit -m "Added new git submodule PoC in 'lib\PoC' (PoC-Library)."


[git_submod]: http://git-scm.com/book/en/v2/Git-Tools-Submodules

### 2. Configuring PoC on a local system

To run PoC's automated testbenches or use the netlist compilaltion scripts of PoC, it's required to configure a synthesis and simulation tool chain.

    cd <ProjectRoot>
    cd lib\PoC\
    .\poc.ps1 --configure

### 3. Compiling shipped Xilinx IPCores (*.xco files) to netlists

The PicoBlaze Library and the PoC Library are shipped with some pre-configured IPCores from Xilinx. These IPCores are shipped as \*.xco files and need to be compiled to netlists (\*.ngc files) and there auxillary
files (\*.ncf files; \*.vhdl files; ...). This can be done by invoking PoC's `Netlist.py` through one of the
provided wrapper scripts: netlist.[sh|ps1].

Compiling needed IPCores from PoC for a KC705 board:

    cd <ProjectRoot>
    cd lib\PoC\netlist
    foreach ($i in 1..15) {
      .\netlist.ps1 --coregen PoC.xil.ChipScopeICON_$i --board KC705
    }


## See also

 - [Download](Download)
 - [Requirements](Requirements)
 - [Change Log](Changes)
