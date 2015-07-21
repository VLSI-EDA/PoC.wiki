## Table of Content:
 - [Common Requirements](#common-requirements)
	1. [Additional Requirements on Linux](#additional-requirements-on-linux)
	2. [Additional Requirements on Windows](#additional-requirements-on-windows)
 - [Optional Tools](#optional-tools)
	4. [For Linux](#for-linux)
	5. [For Windows](#for-windows)

------

### Common Requirements:

 - Synthesis tool chains:
     - Xilinx ISE 14.7 or
     - Xilinx Vivado 2014.x or
 - Simulation tool chains:
     - Xilinx ISE Simulator 14.7 or
     - Xilinx Vivado Simulator 2014.x or
 - Programming languages and runtimes:
	- [Python 3][python] (&ge; 3.4):
	     - [colorama][colorama]
 - Assembler tool chains:
	 - KCPSM6.exe
	 - [Open PicoBlaze Assembler][opbasm] (opbasm)

 [python]:   https://www.python.org/downloads/
 [colorama]: https://pypi.python.org/pypi/colorama

##### Additional Requirements on Linux:
 - m4 macro pre-processor
 - Debian specific:
	- bash is configured as `/bin/sh` ([read more](https://wiki.debian.org/DashAsBinSh))  
      `dpkg-reconfigure dash`


##### Additional Requirements on Windows:

 - PowerShell 4.0 ([Windows Management Framework 4.0][wmf40])
    - Allow local script execution ([read more][execpol])  
      `PS> Set-ExecutionPolicy RemoteSigned`
    - PowerShell Community Extensions 3.2 ([pscx.codeplex.com][pscx])
 - m4 macro pre-processor

 [wmf40]:   http://www.microsoft.com/en-US/download/details.aspx?id=40855
 [execpol]: https://technet.microsoft.com/en-us/library/hh849812.aspx
 [pscx]:    http://pscx.codeplex.com/

### Optional Tools:


##### For Linux:
 - [Generic Colouriser][grc] (grc) &ge;1.9
	 - Git repository on GitHub -> [https://github.com/garabik/grc](https://github.com/garabik/grc)
	 - *.deb package for Debian -> [http://kassiopeia.juls.savba.sk/~garabik/software/grc/](http://kassiopeia.juls.savba.sk/~garabik/software/grc/)

 [grc]:     http://kassiopeia.juls.savba.sk/~garabik/software/grc.html


##### For Windows:
 - [posh-git][posh_git] - PowerShell integration for Git  
   Installing posh-git with PsGet package manager: `Install-Module posh-git`
 
 [posh_git]: https://github.com/dahlbyk/posh-git
 

## See also

 - [Download](Download)
 - [Integration](Integration)
 - [Configuration](Configuration)
 - [Change Log](Changes)
