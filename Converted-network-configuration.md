The convertor generates two files, `name_gen.cpp` and `name_gen.h`, where name is the value defined in the `INPUT` section of the .ini file, typically the name of the network. It is strongly advised to generate the documentation related to the generated source code for more detailed information.

## Source code documentation

The documentation is using [Doxygen](http://www.stack.nl/~dimitri/doxygen/). When running the tool, a doc folder is created, as well as the doxygen configuration files:
* Doxyfile: the doxygen configuration file.
* pages.dox: Front page of the doxygen documentation, containing a summary of the network conversion.
* name.dot: Dot file defining the graph of the converted network; will be included directly in the documentation (front page).

To generate the documentation under Windows console, the following command can be run, assuming doxygen is installed, from the doc folder:
```
c:\DVSDK\application> cd CaffeGoogLeNet\doc
c:\DVSDK\application\CaffeGoogLeNet\doc> doxygen
```

The result of the documentation is available at `CaffeGoogLeNet/doc/html/html/index.html`, which can be opened using any browser.

## Source code of network configuration

The convertor generate source code of network configuration, which currently contains register settings of convolution and fully connected modules. A short overview of the generated source code is given below using the CaffeGoogLeNet as example.

If one checks the network class definition, for instance in `CaffeGoogLeNet_gen.h`, it is defined as follows:
```CPP
#pragma once

#include "dmp_network.h"

class CCaffeGoogLeNet : public CDMP_Network
{...}
```

