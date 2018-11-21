This chapter shows how to use a converted network in your application.

## How to use DV network in your application 
Here is the short example of CaffeGoogLeNet.
Typically, one only needs to follow these steps to run a converted network:
```CPP
#include "CaffeGoogLeNet_gen.h"
// Define and initialize the network object
CCaffeGoogLeNet network;
if (!network.Initialize())
  return -1;
if (!network.LoadWeights(FILENAME_WEIGHTS))
  return -1;
if (!network.Commit())
  return -1;

// Get input buffer address
void* ddr_buf_a_cpu = network.get_network_input_addr_cpu();

// Copy image data to input buffer @1
memcpy(ddr_buf_a_cpu, imgProc, IMAGE_W * IMAGE_H * 3 * 2);

// Running the network
network.RunNetwork();

// Get the result
std::vector<float> networkOutput;
network.get_final_output(networkOutput);
```
Note: It is not guaranteed an input buffer is not changed after `network.RunNetwork()`.

Note: some networks may have more than one output buffers. In this case, one need to pass the index as the secondary parater to `get_final_output()` method, as follows:

```CPP
// Get number of network output layers
count = network.get_output_layer_count();
//...
network.get_final_output(networkOutput, index);
```

The generated doxygen document will also give informations of index and output buffer mapping.

See [Network API](Network-API) for details of the each functions.

* @1 Give your input image to network in correct way as describeld in [Network input output layout](Network-input-output-layout).


## Build an application
This section shows how to build your application which uses DV network with an example of `dv-sdk/application/CaffeGoogLeNet` of sample applications.

The CaffeGoogLeNet application mainly consists of `CaffeGoogLeNet_gen.cpp` (DV network part) and `googleNet.cpp` (application part).
In addition, `CaffeGoogLeNet_gen.cpp` depends on `dv-sdk/application/common/src/dmp_network.cpp`.
Therefore you can build the application by compiling these three sources and linking them.
Of course, you can make the application by building shared libraries for each sources as the sample application does.

On compiling each source code, please make the compiler include header files of DV user-space driver and `dmp_network.h` by specifying options such as `-I../../dv-user-driver/include -I../common/include`.
`CaffeGoogLeNet_gen.cpp` and `dmp_network.cpp` depends on `dmp_network.h` and headers of the driver respectively.
You can build the application by linking the object files with linker option such as `-L../../dv-user-driver -ldmpdv` to enable DV user-space driver linked dynamically, after the compilation. 