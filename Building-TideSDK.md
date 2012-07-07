# Summary
This document describes how to build TideSDK (previously known as Titanium Desktop) on MacOS, Windows and Linux.  
2012-06-11 - All platforms checked and document updated.

# Requirements
* scons 2.0.1 — build tool
* git — version control

## Mac OSX

### 10.6.x Snow Leopard
* You will need the following tools: scons, git, and pkgconfig. All can be installed via homebrew (https://github.com/mxcl/homebrew/)
* `git clone git://github.com/TideSDK/TideSDK`
* Go into that folder, and `git submodule update --init`
* kroll is a submodule for the project. So `cd kroll` and `git checkout master`. This will set kroll to it's master branch. 
* Open /kroll/site_scons/kroll.py - line 128 - Remove the '-Werror' option. 
* Start the build! 
* To run the build, you have a few options:
* Build and run the tests: `scons -s debug=1 drillbit run=1`
* Build and create Titanium SDK Installer.app (will be in your build folder): `scons -s debug=1 sdkinstaller`

####Notes:

* Build successful: June 8, 2012 (fairwinds)
* Issues: path issues on bundling to investigate:
```
LightWeightCopyTree(["-Users-prattd-Desktop-titanium_desktop-kroll-libkroll-support=-Users-prattd-Desktop-titanium_desktop-build-osx-runtime"], [])
    -> /Users/prattd/Desktop/titanium_desktop/build/osx/runtime//rootcert.pem does not exist
        -> Copying /Users/prattd/Desktop/titanium_desktop/kroll/libkroll/support ==> /Users/prattd/Desktop/titanium_desktop/build/osx/runtime
LightWeightCopyTree(["-Users-prattd-Desktop-titanium_desktop-kroll-thirdparty-osx-i386-r7-php-lib=-Users-prattd-Desktop-titanium_desktop-build-osx-modules-php"], [])
    -> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/php//._libltdl.3.dylib does not exist
        -> Copying /Users/prattd/Desktop/titanium_desktop/kroll/thirdparty-osx-i386-r7/php/lib ==> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/php
LightWeightCopyTree(["-Users-prattd-Desktop-titanium_desktop-modules-ti.UI-support=-Users-prattd-Desktop-titanium_desktop-build-osx-modules-tiui"], [])
    -> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tiui//default.css does not exist
        -> Copying /Users/prattd/Desktop/titanium_desktop/modules/ti.UI/support ==> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tiui
LightWeightCopyTree(["-Users-prattd-Desktop-titanium_desktop-modules-ti.Network-support=-Users-prattd-Desktop-titanium_desktop-build-osx-modules-tinetwork"], [])
    -> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tinetwork//tinetworkmodule.js does not exist
        -> Copying /Users/prattd/Desktop/titanium_desktop/modules/ti.Network/support ==> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tinetwork
LightWeightCopyTree(["-Users-prattd-Desktop-titanium_desktop-modules-ti.Filesystem-support=-Users-prattd-Desktop-titanium_desktop-build-osx-modules-tifilesystem"], [])
    -> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tifilesystem//tifilesystemmodule.js does not exist
        -> Copying /Users/prattd/Desktop/titanium_desktop/modules/ti.Filesystem/support ==> /Users/prattd/Desktop/titanium_desktop/build/osx/modules/tifilesystem
```

* Build successful: June 8, 2012 (nazcasistemas)
* Some errors was shown at the end but it allowed to generate the package
 ```
[20:03:10:993] [Titanium.JavaScript] [Information] Loading JS path=/Users/paco/Library/Application Support/Titanium/modules/osx/tiprocess/1.2.0.RC6e/tiprocessmodule.js
[20:03:10:994] [Titanium.Host] [Information] Loaded module = tiprocess
[20:03:12:080] [Titanium.JavaScript.KJSUtil] [Debug] Evaluating JavaScript file at: /Users/paco/Library/Application Support/Titanium/modules/osx/tiui/1.2.0.RC6e/ui.js
[20:03:33:872] [Titanium.Host] [Notice] Received exit signal (0)
[Sat Jun  9 15:03:33 2012]  Script:  '-'
/Users/martin/app/php-5.3-svn/Zend/zend_objects.c(31) :  Freeing 0x1747E688 (44 bytes), script=-
[Sat Jun  9 15:03:33 2012]  Script:  '-'
/Users/martin/app/php-5.3-svn/Zend/zend_objects.c(32) :  Freeing 0x1747E6E4 (32 bytes), script=-
/Users/martin/app/php-5.3-svn/Zend/zend_alloc.c(2412) : Actual location (location was relayed)
=== Total 2 memory leaks detected ===
 ```

### OSX 10.7.x Lion

* Xcode 4.3
* pkgconfig — install via ports:
  ```
  $ sudo port install git pkgconfig
  ```
* or homebrew
  ```
  $ brew install git
  ```

####Notes:

* upgrade to scons 2.1.0
* use -s (silent) option
* modify kroll/site_scons/kroll.py
  * adjust 10.5 -> 10.6
* remove the -Werror option
* Build successful: June 8, 2012 (joshthecoder)

####Issues:

  * A few warnings with the framework version bump

## Windows
* Windows XP SP2 (or greater), Windows Vista, or Windows 7
* Visual Studio 2005 with the following:
  * Microsoft Visual Studio 2005 Team Suite Service Pack 1
  * Visual Studio 2005 Service Pack 1 ATL Security Update
or

* Visual C++ 2005 Express with the following:
  * Microsoft Visual C++ Express 2005 Service Pack 1
  * Visual Studio 2005 Service Pack 1 ATL Security Update
* Windows Server 2003 Platform SDK 2003 R2
* Python 2.5.4 32-bit

####Extra steps for Windows
* Register Platform SDK 2003 with Visual Studio: Start > Programs > Microsoft Platform SDK for Windows Server 2003 R2 > Visual Studio Registration > Register PSDK Directories with Visual Studio
* Add the following to your PATH environment variable: C:\Python25;C:\Python25\Scripts

####Steps to compile (Windows)
* In order to get the compilation done on Windows, use the v1.2-windows branch following this steps:
```
git clone git://github.com/TideSDK/titanium_desktop
cd titanium_desktop
git checkout v1.2-windows
git submodule update --init
scons debug=1 sdkinstaller run=1
```

####Notes
* Compilation done Windows 7 x64 on v1.2-windows June 9, 2012: (nazcasistemas)
  + The information for this is on the above instructions.
* Compilation failed Windows 7 x64 on master June 8, 2012: (nazcasistemas)
  + This was the error shown before getting the right way to compile:
```
cl /Fobuild\win32\objs\modules\tiui\win\UIWin.obj /c modules\ti.UI\win\UIWin.cpp
 /nologo /Z7 /EHsc /GR /MD /MD /DUNICODE /D_UNICODE /TP /nologo /Z7 /EHsc /GR /M
D /MD /DUNICODE /D_UNICODE /DOS_WIN32=1 /D_OS_NAME=win32 /D_PRODUCT_VERSION=1.2.
0.RC6e /D_PRODUCT_NAME=Titanium /D_GLOBAL_NS_VARNAME=Titanium /D_CONFIG_FILENAME
=tiapp.xml /D_BOOT_RUNTIME_FLAG= /D_BOOT_HOME_FLAG= /D_DISTRIBUTION_URL=api.appc
elerator.net /D_CRASH_REPORT_URL=api.appcelerator.net/p/v1/app-crash-report /DOS
_32=1 /DDEBUG=1 /DWIN32_CONSOLE=1 /DMODULE_NAME=tiui /DMODULE_VERSION=1.2.0.RC6e
 "/IC:\Program Files\Microsoft Visual Studio 8\VC\atlmfc\include" "/IC:\Program
Files\Microsoft Platform SDK for Windows Server 2003 R2\include" /I. /Ikroll /Ib
uild\win32\sdk\include /Imodules\ti.App /Ikroll\thirdparty-win32-i386-r43\poco\i
nclude /Ikroll\thirdparty-win32-i386-r43\webkit\include /Ikroll\thirdparty-win32
-i386-r43\webkit\include /Ikroll\thirdparty-win32-i386-r43\icu\include
UIWin.cpp

modules\ti.UI\win\UIWin.cpp(66) : error C2275: 'CanPreprocessURLCallback' : illegal use of this type as an expression
        kroll\thirdparty-win32-i386-r43\webkit\include\WebKit/WebKitTitanium.h(24) : see declaration of 'CanPreprocessURLCallback'
modules\ti.UI\win\UIWin.cpp(67) : error C2275: 'PreprocessURLCallback' : illegal use of this type as an expression
        kroll\thirdparty-win32-i386-r43\webkit\include\WebKit/WebKitTitanium.h(25) : see declaration of 'PreprocessURLCallback'
scons: *** [build\win32\objs\modules\tiui\win\UIWin.obj] Error 2
scons: building terminated because of errors.
```

* Compilation failed Windows 7 x64 on Windows 1.2 branch June 8, 2012: (nazcasistemas)

```
cl /Fobuild\win32\objs\modules\tiui\UIModule.obj /c modules\ti.UI\UIModule.cpp /nologo /Z7 /EHsc /GR /MD /MD /DUNICODE /D_UNICODE /TP /nologo /Z7 /EHsc /GR /MD /MD /DUNICODE /D_UNICODE /DOS_WIN32=1 /D_OS_NAME=win32 /D_PRODUCT_VERSION=1.2.0.RC6d /D_PRODUCT_NAME=Titanium /D_GLOBAL_NS_VARNAME=Titanium /D_CONFIG_FILENAME=tiapp.xml /D_BOOT_RUNTIME_FLAG= /D_BOOT_HOME_FLAG= /D_DISTRIBUTION_URL=api.appcelerator.net /D_CRASH_REPORT_URL=api.appcelerator.net/p/v1/app-crash-report /DOS_32=1 /DDEBUG=1 /DWIN32_CONSOLE=1 /DMODULE_NAME=tiui /DMODULE_VERSION=1.2.0.RC6d "/IC:\Program Files\Microsoft Visual Studio 8\VC\atlmfc\include" "/IC:\Program Files\Microsoft Platform SDK for Windows Server 2003 R2\include" /I. /Ikroll /Ibuild\win32\sdk\include /Imodules\ti.App /Ikroll\thirdparty-win32-i386-r43\poco\include /Ikroll\thirdparty-win32-i386-r43\webkit\include /Ikroll\thirdparty-win32-i386-r43\webkit\include /Ikroll\thirdparty-win32-i386-r43\icu\include
UIModule.cpp
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(83) : error C3083: 'Script': the symbol to the left of a '::' must be a type
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(83) : error C2039: 'GetInstance' : is not a member of 'kroll'
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(83) : error C2227: left of '->CanEvaluate' must point to class/struct/union/generic type
        type is ''unknown-type''
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(83) : error C3861: 'GetInstance': identifier not found
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(90) : error C3083: 'Script': the symbol to the left of a '::' must be a type
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(90) : error C2039: 'GetInstance' : is not a member of 'kroll'
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(90) : error C2227: left of '->Evaluate' must point to class/struct/union/generic type
        type is ''unknown-type''
c:\nazca proyectos\tidesdk\titanium_desktop\modules\ti.ui\ScriptEvaluator.h(90) : error C3861: 'GetInstance': identifier not found
scons: *** [build\win32\objs\modules\tiui\UIModule.obj] Error 2
scons: building terminated because of errors.
```

* If you get the error:
"No Python installation found in memory" or "No Python installation found in registry"
when installing scons, please make sure the python you got was 32 bits.

## Linux

###Ubuntu / Debian

At the time of the 1.2.0.RC6e SDK, an up-to-date Natty 11.04 is recommended. It is not known if 11.04 will be supported in the 1.2.0 GA release, most likely only 10.10 will be.

```
sudo apt-get install build-essential ruby rubygems libzip-ruby1.9.1 scons libxml2-dev libgtk2.0-dev python2.6-dev ruby-dev libdbus-glib-1-dev libnotify-dev libgstreamer0.10-dev libxss-dev libcurl4-openssl-dev git-core libsoup2.4-1 libsoup2.4-dev libsoup-gnome2.4-dev libicu-dev libgnutls-dev libjpeg8-dev libcurl4-openssl-dev libenchant-dev
```
Please note the python2.6-dev package included on 2012-06-08.

In addition, the follow are needed to compile webkit gtk+ 1.4.2, libgcrypt and libgnutls
```
sudo apt-get install bison flex gperf libjpeg8-dev libgail-dev libxt-dev libsqlite3-dev libxslt1-dev libgstreamer-plugins-base0.10-dev libgpgme11-dev
```
###Fedora (NOT up to date for 1.2.0, see Ubuntu / Debian)
```
sudo yum install gcc gcc-c++ git-core python-devel ruby-devel scons gtk2-devel gstreamer-devel libnotify-devel libXScrnSaver-devel libcurl-devel
```
####Notes:
* Build successful: June 8, 2012 Ubuntu 11.04 i386/x86_64 (nazcasistemas)
* Ensure development python is available on system for python headers.
* We used the next workaround on early compilations, after we installed ubuntu 11.04 this was not needed anymore: kroll/modules/python/python_module.cpp:64:20: error: variable 'gstate' set but not used [-Werror=unused-but-set-variable] was avoided using CXXFLAGS=-Wno-unused-but-set-variable
* Issues: When deploying, following error showed up and after it told that the deploy was successful the process hanged:
```
[02:06:47:459] [Titanium.Host] [Error] Could not load module (/home/paco/.titanium/modules/linux/php/1.2.0.RC6e/libphpmodule.so): "Error loading module (/home/paco/.titanium/modules/linux/php/1.2.0.RC6e/libphpmodule.so): libicui18n.so.38: cannot open shared object file: No such file or directory
"
```
The lines identified on Mac compilation are present here also.

## Get the code
* Note this works on MacOS and Linux 32 and 64, for Windows installation see note above.
```
$ git clone git://github.com/TideSDK/titanium_desktop
$ cd titanium_desktop
$ git submodule update --init
$ cd kroll
$ git checkout master
$ cd ..
```

## Keeping up to date

When keeping up to date, it is important to pull both titanium_desktop and kroll:
```
$ git pull
$ cd kroll
$ git pull
$ cd ..
```
## Building and running

### TideSDK
If you want to install the TideSDK, it's a good idea to first remove any previous SDK installations. To remove only the SDK from a TideSDK install directory simply remove [install directory]/sdks/[version] and not the entire install directory.

To build and install the SDK run:
```
$ scons debug=1 sdkinstaller run=1
```

Unit test suite
```
$ scons debug=1 drillbit run=1
```

Testapp
```
$ scons debug=1 testapp run=1
```

Building distribution packages
```
$ scons debug=1 dist
```
####Notes
2012-06-11 (nazcasistemas) - The testapp is not working, still trying to get drillbit (it is built but the tests are not working). sdkinstaller and dist are working fine.

###Ruby
In order to get ruby working, dubcanada was able to compile them modifying the version used on SCons inside:  
*kroll\modules\ruby\SConscript*  
The path in there was 10.0 and should be 11.00
 
## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.
* Original sources of build documentation copyright (c) Appcelerator Inc.

CONTRIBUTORS:

* Paco Zarate