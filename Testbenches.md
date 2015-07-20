## Table of Content:
 - [Quick Example](quick-example)
 - [Running a testbench](running-a-testbench)
	- [Xilinx ISE Simulator](xilinx-ise-simulator)
	- [Xilinx Vivado Simulator](xilinx-vivado-simulator)
	- [Mentor Graphics QuestaSim](mentor-graphics-questasim)
	- [GHDL + GTKwave](ghdl-gtkwave)
 - [Debugging](debugging)

------
**The PoC-Library** offers testbenches for mostly every provided module and
package. These testbenches can be launched from console window by invoking the
testbench programm through one of the plattform specific wrapper scripts.

The PoC-Library supports the following simulator tool chains:

 - Xilinx ISE Simulator (iSim)
 - Xilinx Vivado Simulator (xSim)
 - Mentor Graphics QuestaSim (vSim)
 - GHDL + GTKwave

> All Windows command line instructions are intended for **Windows PowerShell**, if not marked otherwise.
> So executing the following instructions in Windows Command Prompt (`cmd.exe`) won't function or result
> in errors! PowerShell is shipped with Windows since Vista. See the [requirements](Requirements) wiki
> page on where to download or update PowerShell.
> 
> **Is PoC already configured on the system?** If not, run the following configuration step, to tell
> PoC which tool chains are installed and where. Follow the instructions on the screen. See the
> [Configuration](Configuration) wiki page for more details.
>
>     cd <PoCRoot>
>     .\poc.ps1 --configure
>      

## Quick Example

The following quick example uses the Xilinx ISE Simulator to compile a testbench for the module
`arith_prng.vhdl` (Pseudo Random Number Generator - prng). The VHDL file is located at
`<PoCRoot>/src/arith/` and virtually a member in the `PoC.arith` namespace. So the module can be
identified by an unique name: `PoC.arith.prng`, which is passed to the testbench script.

The first option chooses iSim (`--isim`) as the simulator and passes the module name as parameter.
The option `-l` enables extended logging and option `-g` opens in GUI-mode. If a waveform file is
present (for ex. *.wcfg for iSim), then it is preloaded into the simulator GUI.

    cd <PoCRoot>\tb
    .\testbench.ps1 --isim PoC.arith.prng -lg

[![][arith_prng_tb]][arith_prng_tb]

 [arith_prng_tb]: images/arith_prng_tb.png

## Running a testbench

A testbench is supervised by PoC's `<PoCRoot>\py\Testbench.py`, which offers a common interface to all
simulators. Unfortunately, every system has it's specialties, so a wrapper script is needed as abstraction
from the host's system. On Windows it's `testbench.ps1`, on Linux `testbench.sh`, located in `<PoCRoot>\tb`.

##### Linux:

    cd <PoCRoot>/tb
    ./testbench.sh <options> <simulator> <module>

##### Windows (PowerShell):

    cd <PoCRoot>\tb
    .\testbench.ps1 <options> <simulator> <module>

The testbench supervisor offers several common options, which are listed below:

##### Common options

| **Short**  | **Long**  | **Description**                |
|------------|-----------|--------------------------------|
| -h         | --help    | Print a help page              |
| -l         |           | Show log messages              |
| -v         |           | Print more messages            |
| -d         |           | Debug mode (print everything)  |
| -D         |           | Debug wrapper script           |
| -q         |           | Quiet-mode (print nothing)     |
| -r         |           | Show report                    |

One of the supported simulators can be choosen, if installed and configured in PoC:

| **Option**        | **Simulator**              |
|-------------------|----------------------------|
| --isim <module>   | Xilinx ISE Simulator       |
| --xsim <module>   | Xilinx Vivado Simulator    |
| --vsim <module>   | QuestaSim Simulator        |
| --ghdl <module>   | GHDL Simulator             |


### Xilinx ISE Simulator

| **Short**  | **Long**          | **Description**                |
|------------|-------------------|--------------------------------|
|            | --isim <module>   | Use Xilinx ISE Simulator       |
| -g         | --gui             | Start in GUI-mode, open *.wcfg if available  |


##### Example:

    cd <PoCRoot>\tb
    .\testbench.ps1 --isim PoC.arith.prng -g

## Xilinx Vivado Simulator

| **Short**  | **Long**          | **Description**                |
|------------|-------------------|--------------------------------|
|            | --xsim <module>   | Use Xilinx Vivado Simulator    |
| -g         | --gui             | Start in GUI-mode, open *.wcfg if available  |

##### Example:

    cd <PoCRoot>\tb
    .\testbench.ps1 --xsim PoC.arith.prng -g

### Mentor Graphics QuestaSim

| **Short**  | **Long**          | **Description**                |
|------------|-------------------|--------------------------------|
|            | --vsim <module>   | Use QuestaSim Simulator        |
| -g         | --gui             | Start in GUI-mode, open *.wdo if available |
|            | --std [87|93|02|08]  | Select a VHDL standard      |

##### Example:

    cd <PoCRoot>\tb
    .\testbench.ps1 --vsim PoC.arith.prng -g

### GHDL + GTKwave

| **Short**  | **Long**          | **Description**                |
|------------|-------------------|--------------------------------|
|            | --ghdl <module>   | Use GHDL Simulator             |
| -g         | --gui             | Start GTKwave if installed; Open *.gtkw if available  |
|            | --std [87|93|02|08]  | Select a VHDL standard      |

##### Example:

    cd <PoCRoot>\tb
    .\testbench.ps1 --ghdl PoC.arith.prng -g

## Debugging


## See also

 - [Integration](Integration)
 - [Configuration](Configuration)
