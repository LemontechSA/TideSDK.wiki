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

## Ensure Developer Directory is Set
```
sudo xcode-select -switch /Applications/Xcode.app/Contents/Developer
```

## Checkout the Sources

Note that developmental sources are up to date on the develop branch. The master is stable source that will only be merged from the development branch for releases or hot fixes. We are currently building for 10.6 SDK which will be tagged as we work out the deprecations for 10.7.

```
git clone git://github.com/TideSDK/TideSDK
cd TideSDK
git checkout develop
git submodule update --init
cd kroll
git checkout develop
cd ..
```

## Modify Kroll if using 10.7 SDK since develop uses 10.6:

In the Kroll.py above, change 10.6 to 10.7 on lines 135-137 wherever you see it.

## Build with Installer

```
scons -s debug=1 sdkinstaller run=1
```

## Build and Run Unit Tests

```
scons -s debug=1 drillbit run=1
```

## Tracebacks/Notes

For 10.6 SDK:

https://gist.github.com/b72b361600ddad1d31dc

For 10.7 SDK:

https://gist.github.com/3fb2ff1b004ea4bf1c31


## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.
* Original sources of build documentation copyright (c) Appcelerator Inc.

CONTRIBUTORS:
* David Pratt
* Francisco Zarate
* Daegalus
* Dubcanada