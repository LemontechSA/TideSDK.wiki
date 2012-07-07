## Prerequisites

* Xcode 4.3.3
* scons 2.1.0
* git
* pkgconfig

## Install Prerequisites

* pkgconfig — install via ports:
  ```
  $ sudo port install git pkgconfig
  ```
* or homebrew
  ```
  $ brew install git pkgconfig
  ```

## Checkout the Sources

```
git clone git://github.com/TideSDK/TideSDK
cd TideSDK
git submodule update --init
cd kroll
git checkout master
cd ..
```

## Modify Kroll

Open /kroll/site_scons/kroll.py - line 128:

Remove the '-Werror' option. 

## Build with Installer

```
scons debug=1 sdkinstaller run=1
```

## Build and Run Unit Tests

```
scons debug=1 drillbit run=1
```

## Tracebacks/Notes
```
Include notes here
```

## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.
* Original sources of build documentation copyright (c) Appcelerator Inc.

CONTRIBUTORS:
* David Pratt
* Francisco Zarate
* Mitchell Amihod