* Builds in x86 machines with exact set of changes which are required to be done for compiling in 11.10.

* Only one extra thing which we need to do is as below:
* remove all the glib headers from "kroll/thirdparty-linux-i386-r41/webkit/include/g*" Use all the system headers.
* remove all the glib libraries from "kroll/thirdparty-linux-i386-r41/webkit/lib/g*" Use all the system headers.


## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 Mital Vora (for TideSDK). All rights reserved.

CONTRIBUTORS:

* Mital Vora