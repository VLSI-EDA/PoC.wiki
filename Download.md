## Table of Content:
 - [Download the library as an archive from GitHub](#download-the-library-as-an-archive-from-github)
 - [Downloading the library with `git clone`](#downloading-the-library-with-git-clone)
	1. [Linux](#linux)
	2. [Windows (PowerShell)](#windows-powershell)
 - [Adding the library as a git submodule into another git repo](#adding-the-library-as-a-git-submodule-into-another-git-repo)
	1. [Linux](#linux)
	2. [Windows (PowerShell)](#windows-powershell)

------
**The PoC-Library** can be downloaded as a [zip-file][download] or cloned with `git clone`.

| **Protocol**  | **URL**                                               |
|---------------|-------------------------------------------------------|
| SSH           | ssh://git@github.com:VLSI-EDA/PoC.git   |
| HTTPS         | https://github.com/VLSI-EDA/PoC.git     |

> All Windows command line instructions are intended for **Windows PowerShell**, if not marked otherwise. So executing the following instructions in Windows Command Prompt (`cmd.exe`) won't function or result in errors! PowerShell is shipped with Windows since Vista. See the [requirements](Requirements) wiki page on where to download or update PowerShell.

 [download]: https://github.com/VLSI-EDA/PoC/archive/master.zip

## Download the library as an archive from GitHub

The latest `master` branch can be downloaded as a [zip-file][download] on the repository's [main page][pb_lib].

 [pb_lib]: https://github.com/VLSI-EDA/PoC


## Downloading the library with `git clone`

The following commands create a `PoC/` folder and clone the repository onto a local computer's drive. See the [Cloning a Repository](https://help.github.com/articles/cloning-a-repository/) article on GitHub for more details. The GitHub documentation will use the remote name `github` instead of git's default name `origin` in all references. See section [Renaming remotes](#renaming-remotes) for details.

##### Linux:

    cd <GitRoot>
    git clone --recursive git@github.com:VLSI-EDA/PoC.git PoC
    cd PoC
    git remote rename origin github

##### Windows (PowerShell):

    cd <GitRoot>
    git clone --recursive git@github.com:VLSI-EDA/PoC.git PoC
    cd PoC
    git remote rename origin github

**Note:** The option `--recursive` performs a recursive clone operation for all integrated [git submodules][git_submod]. An additional `git submodule init` and `git submodule update` is not needed anymore. 

## Adding the library as a git submodule into another git repo

The PoC-Library is meant to be included in other project or repos as a submodule. Therefore it's recommended to create a library folder and add The PoC-Library and it's dependencies as git submodules.

The following command line instructions will create a library folder `lib/` and clone all depenencies
as git [submodules][git_submod] into subfolders.

##### Linux:

    cd <ProjectRoot>
    mkdir lib
    
    git submodule add git@github.com:VLSI-EDA/PoC.git lib/PoC
    cd lib/PoC
    git remote rename origin github
    cd ../..
    git add .gitmodules lib/PoC
    git commit -m "Added new git submodule PoC in 'lib/PoC' (PoC-Library)."
    
##### Windows (PowerShell):

    cd <ProjectRoot>
    mkdir lib -ErrorAction SilentlyContinue; cd lib
    git submodule add git@github.com:VLSI-EDA/PoC.git PoC
    cd PoC
    git remote rename origin github
    cd ..\..
    git add .gitmodules lib\PoC
    git commit -m "Added new git submodule PoC in 'lib\PoC' (PoC-Library)."

[git_submod]: http://git-scm.com/book/en/v2/Git-Tools-Submodules


## See also

 - [Requirements](Requirements)
 - [Integration](Integration)
 - [Change Log](Changes)
