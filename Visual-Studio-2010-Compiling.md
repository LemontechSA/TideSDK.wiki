The following changes were made to make decent progress on compiling Tide with VS2010 on a x64 machine (I have modified hte instructions to be targeted for VS2010 Express, if you want a VS2010 standard install, change 10.0Exp to 10.0 and fix the paths to point to the normal install)

## Scons Changes:

### File: python27\Lib\site-packages\scons-2.1.0-py2.7-win32.egg\scons-2.1.0\SCons\Tools\MSCommon\vc.py
* Line 306 and 307 - Change everything after the equals to: '10.0Exp'
```
    msvc_version = '10.0Exp'
    msvs_version = '10.0Exp'
```

## TideSDK Changes

### File: TideSDK\kroll\site_scons\kroll.py

* Line 57: Change the path to something like this: C:\\Program Files (x86)\\Microsoft SDKs\\Windows\\v7.0A
* Line 58: Change the path to something like this: C:\\Program Files (x86)\\Microsoft Visual Studio 10.0
* (Note: If you are on a 32-bit Windows, do not include the (x86) in the path)
```
		add_environ_arg('MSPSDK', 'Path of the Microsoft Platform SDK', 'C:\\Program Files (x86)\\Microsoft SDKs\\Windows\\v7.0A')
		add_environ_arg('MSVS', 'Path of Microsoft Visual Studio', 'C:\\Program Files (x86)\\Microsoft Visual Studio 10.0')
```

### File: TideSDK\installer\win32\titanium_actions.cpp
* Line 21: Remove the =_NetInstall@4 from the line.
* Line 22: Remove the =_Clean@4 from the line.
```
#pragma comment(linker, "/EXPORT:NetInstall")
#pragma comment(linker, "/EXPORT:Clean")
```