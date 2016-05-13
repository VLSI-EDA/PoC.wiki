Table of Content:
--------------------------------------------------------------------------------
 - [Common Requirements](#common-requirements)
	1. [Additional Requirements on Linux](#additional-requirements-on-linux)
	2. [Additional Requirements on Windows](#additional-requirements-on-windows)
 - [Optional Tools](#optional-tools)
	4. [For Linux](#for-linux)
	5. [For Windows](#for-windows)

--------------------------------------------------------------------------------

The PoC-Library comes with some scripts to ease most of the common tasks, like
running testbenches or generating IP cores. We choose to use Python as a platform
independent scripting environment. All Python scripts are wrapped in PowerShell
or Bash scripts, to hide some platform specifics of Windows or Linux.

## Common Requirements:

 - Programming languages and runtimes:
	- [Python 3][python] (&ge; 3.5):
	     - [colorama][colorama]
	     - [py-flags][py-flags]
 - Synthesis tool chains:
     - Xilinx ISE 14.7 or
     - Xilinx Vivado 2015.4 or
     - Altera Quartus II 13.x
 - Simulation tool chains:
     - Xilinx ISE Simulator 14.7 or
     - Xilinx Vivado Simulator 2016.1 or
     - Mentor Graphics ModelSim Altera Edition or
     - Mentor Graphics QuestaSim or
     - [GHDL][ghdl] and [GTKWave][gtkwave]

 [python]:		https://www.python.org/downloads/
 [colorama]:	https://pypi.python.org/pypi/colorama
 [py-flags]:	https://pypi.python.org/pypi/py-flags
 [ghdl]:		https://sourceforge.net/projects/ghdl-updates/
 [gtkwave]:		http://gtkwave.sourceforge.net/

##### Additional Requirements on Linux:

 - Debian specific:
	- bash is configured as `/bin/sh` ([read more](https://wiki.debian.org/DashAsBinSh))  
      `dpkg-reconfigure dash`


##### Additional Requirements on Windows:

 - PowerShell 4.0 ([Windows Management Framework 4.0][wmf40])
    - Allow local script execution ([read more][execpol])  
      `PS> Set-ExecutionPolicy RemoteSigned`
    - PowerShell Community Extensions 3.2 ([pscx.codeplex.com][pscx])

 [wmf40]:   http://www.microsoft.com/en-US/download/details.aspx?id=40855
 [execpol]: https://technet.microsoft.com/en-us/library/hh849812.aspx
 [pscx]:    http://pscx.codeplex.com/

## Optional Tools:


##### For Linux:

 - [Generic Colouriser][grc] (grc) &ge;1.9
	 - Git repository on GitHub -> [https://github.com/garabik/grc](https://github.com/garabik/grc)
	 - *.deb package for Debian -> [http://kassiopeia.juls.savba.sk/~garabik/software/grc/](http://kassiopeia.juls.savba.sk/~garabik/software/grc/)

 [grc]:     http://kassiopeia.juls.savba.sk/~garabik/software/grc.html


##### For Windows:

 - [posh-git][posh_git] - PowerShell integration for Git  
   Installing posh-git with [PsGet][psget] package manager: `Install-Module posh-git`
 
 [psget]:		http://psget.net/
 [posh_git]:	https://github.com/dahlbyk/posh-git
 