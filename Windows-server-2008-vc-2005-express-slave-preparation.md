## Prerequisites

* OS and Compiler
    * [Visual C++ 2005 Express](http://go.microsoft.com/fwlink/?LinkId=51410) with the following:
      * [Microsoft Visual C++ Express 2005 Service Pack 1](http://download.microsoft.com/download/7/7/3/7737290f-98e8-45bf-9075-85cc6ae34bf1/VS80sp1-KB926748-X86-INTL.exe)
      * [Visual Studio 2005 Service Pack 1 ATL Security Update](http://www.microsoft.com/downloads/details.aspx?FamilyID=7c8729dc-06a2-4538-a90d-ff9464dc0197&displaylang=en)
    * [Windows Server 2003 Platform SDK 2003 R2](http://www.microsoft.com/en-us/download/details.aspx?id=6510)
  
* [Python 2.5.4 32-bit](http://www.python.org/download/releases/2.5.4/)
* [Git](http://git-scm.com/download/win)
* [Scons 1.2.0](http://www.scons.org/download.php)
* [7-zip](http://www.7-zip.org/download.html)

## Install Prerequisites

When installing scons, if you get the error: "No Python installation found in memory" or "No Python installation found in registry", please make sure the python you got was 32 bits.

## Extra Steps
* Register Platform SDK 2003 with Visual Studio: Start > Programs > Microsoft Platform SDK for Windows Server 2003 R2 > Visual Studio Registration > Register PSDK Directories with Visual Studio
* Add the following to your PATH environment variable: C:\Python25;C:\Python25\Scripts;c
(Pending the VC2005 configs)

