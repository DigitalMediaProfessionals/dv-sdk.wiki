This chapter shows how to use a converted network in your application.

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

See [Network API](Network-API) for details of the each functions.

* @1 Give your input image to network in correct way as describeld in [Network input output layout](Network-input-output-layout).