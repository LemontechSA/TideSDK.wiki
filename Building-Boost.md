## OSX Build

```
mkdir boost
wget http://downloads.sourceforge.net/project/boost/boost/1.52.0/boost_1_52_0.tar.gz?r=http%3A%2F%2Fwww.boost.org%2Fusers%2Fhistory%2Fversion_1_52_0.html&ts=1353569467&use_mirror=iweb
tar -zxf boost_1_52_0.tar.gz
cd boost_1.52_0
./bootstrap.sh
./bjam --prefix=../boost threading=multi --layout=tagged address-model=32_64 architecture=x86 install
```

## Copyright and Attribution
The following copyright and attribution applies to this document:

Copyright © 2012 David Pratt. All rights reserved.

CONTRIBUTORS:
