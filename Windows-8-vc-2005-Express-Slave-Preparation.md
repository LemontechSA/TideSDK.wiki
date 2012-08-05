## Prerequisites
* [.NET Framework 3.5](http://download.microsoft.com/download/6/0/f/60fc5854-3cb8-4892-b6db-bd4f42510f28/dotnetfx35.exe)
* [Visual C++ 2005 Express](http://download.microsoft.com/download/8/3/a/83aad8f9-38ba-4503-b3cd-ba28c360c27b/ENU/vcsetup.exe)
* [Microsoft Visual C++ Express 2005 Service Pack 1](http://download.microsoft.com/download/7/7/3/7737290f-98e8-45bf-9075-85cc6ae34bf1/VS80sp1-KB926748-X86-INTL.exe)
* [Visual Studio 2005 Service Pack 1 ATL Security Update](http://www.microsoft.com/downloads/details.aspx?FamilyID=7c8729dc-06a2-4538-a90d-ff9464dc0197&displaylang=en)
* [Windows Server 2003 Platform SDK 2003 R2 (32-bit)](http://download.microsoft.com/download/a/5/f/a5f0d781-e201-4ab6-8c6a-9bb4efed1e1a/PSDK-x86.exe)
* [Windows Server 2003 Platform SDK 2003 R2 (64-bit)](http://download.microsoft.com/download/a/5/f/a5f0d781-e201-4ab6-8c6a-9bb4efed1e1a/PSDK-amd64.exe)
* [Python 2.5.4 32-bit](http://www.python.org/ftp/python/2.5.4/python-2.5.4.msi)
* [Git](http://cloud.github.com/downloads/msysgit/git/Git-1.7.11-preview20120620.exe)
* [Scons 1.2.0](http://voxel.dl.sourceforge.net/project/scons/scons/1.2.0/scons-1.2.0.win32.exe)
* [Java 7](http://javadl.sun.com/webapps/download/AutoDL?BundleId=65699)
* [7zip](http://downloads.sourceforge.net/sevenzip/7z920.exe)

## Install Prerequisites

When installing scons, if you get the error: "No Python installation found in memory" or "No Python installation found in registry", please make sure the python you got was 32 bits.

## Kroll Modifications

The install directory for Windows Server 2003 Platform SDK 2003 R2 is shortened when installed in Windows 8. A change is required to ensure the inclusion of necessary headers. Modify 'Microsoft Platform' to read 'Microsoft Platform SDK' on line.

## Configure Path
Add the following to your path:
```
c:\python25;c:\python25\Scripts\;c:\Program Files\Git\bin;c:\Program Files\7-Zip
```

## Jenkins Considerations

* For Windows you connect using a JNLP connection
* Your git globals must be set or the git plugin to Jenkins will fail:
```
git config --global user.name "Your Name"
git config --global user.email youremail@example.com.
```

Note: If you make a PATH change, disconnect the JNPL agent and reconnect it

# Troubleshooting

* git error

  On the scripts the git should be called git (no .exe) Please check your path includes the git\bin folder (and restart the agent after that) and finally check where it is pointing to on your slave configuration, on tools section. The best way is to add the full filename there e.g. c:/git/bin/git.exe

* cl error

  Please ensure the IDE and bin directories from Visual C++ are included in the path and that you are using python 2.5. There is a patch for scons on python 2.7 but we have still to document it.

## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.

CONTRIBUTORS:

* David Pratt
* Francisco Zarate