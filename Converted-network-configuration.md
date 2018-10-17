The convertor generates two files, `name_gen.cpp` and `name_gen.h`, where name is the value defined in the `INPUT` section of the .ini file, typically the name of the network. It is strongly advised to generate the documentation related to the generated source code for more detailed information.

## Source code documentation

The documentation is using [Doxygen](http://www.stack.nl/~dimitri/doxygen/). When running the tool, a doc folder is created, as well as the doxygen configuration files:
* Doxyfile: the doxygen configuration file.
* pages.dox: Front page of the doxygen documentation, containing a summary of the network conversion.
* name.dot: Dot file defining the graph of the converted network; will be included directly in the documentation (front page).

To generate the documentation under Windows console, the following command can be run, assuming doxygen is installed, from the doc folder:
```console
$ cd CaffeGoogLeNet/doc
$ doxygen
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

The class `CDMP_Network`, defined in `application/common/include/dmp_network.h`, acts as a network layer utility and hide the memory allocations, registers writes, as well as the execution of the network and setting the input and reading the output. See [Network class interface](Network-API#network-class-interface) for the detailed documentation.

The `CCaffeGoogLeNet` class only defines method that are relevant for this particular network. The complete class definition is then defined as:

```CPP
class CCaffeGoogLeNet : public CDMP_Network {
 private:
  void Layer_0();
  void Layer_1();
  //...
  void Layer_16();
  void Layer_17();

 public:
  virtual bool Initialize();
  CCaffeGoogLeNet();
  virtual ~CCaffeGoogLeNet();
};
```

The method `initialize()` will initialize the network and should be called after the network is created.

The methods `Layer_*()` defines all the layer configurations. For example, the first layer is defined as follow in `CaffeGoogLeNet_gen.cpp`:

```CPP
//Layer_0: Convolution Layer
//  ->: conv1/7x7_s2
//  ->: conv1/relu_7x7
//  ->: pool1/3x3_s2
void CCaffeGoogLeNet::Layer_0() {
  get_layer(0).name = "conv1/7x7_s2, conv1/relu_7x7, pool1/3x3_s2";
  dmp_dv_cmdraw_conv_v0& conf = get_layer(0).conv_conf;
  conf.header.size = sizeof(conf);
  conf.header.device_type = DMP_DV_DEV_CONV;
  conf.header.version = 0;
  // Topo: 00000000000000000000000000000001
  conf.topo = 0x1;  // [31:0] Output Destination of each run, 0 = UBUF, 1 = EXTMEM

  // Input Configuration:
  conf.w = 224;  // Input Width
  conf.h = 224;  // Input Height
  conf.z = 1;  // Input Depth
  conf.c = 3;  // Input Channels
  conf.input_buf.mem = io_mem_;
  conf.input_buf.offs = 0;

  // Output Configuration:
  conf.output_buf.mem = io_mem_;
  conf.output_buf.offs = 301056;

  conf.eltwise_buf.mem = NULL;
  conf.eltwise_buf.offs = 0;  // Input byte address for elementwise add (0 = UBUF Input Buffer)
  conf.output_mode = 0;  // 0 = concat, 1 = eltwise add

  // Runs Configuration:
  // ->1 run(s)
  //--------------------------------------------------
  //RUN : 0
  //--------------------------------------------------
  //->: conv1/7x7_s2
  //->: conv1/relu_7x7
  //->: pool1/3x3_s2
  conf.run[0].m = 64;  // Output Channels
  conf.run[0].conv_enable = 1;  // 1 = Enabled, 0 = Disabled
  conf.run[0].p = 7;  // Filter Width and Height
  conf.run[0].pz = 1;  // Filter Depth
  conf.run[0].weight_buf.mem = weights_mem_;
  conf.run[0].weight_buf.offs = 0;
  conf.run[0].weight_fmt = 3;  // Weight format (0 = random access blocks, 1 = compact stream, 3 = 8-bit qunatized stream)
  conf.run[0].conv_pad = 0x3030303;  // bits [7:0] = left padding, bits [15:8] = right padding, bits [23:16] = top padding, bits [31:24] = bottom padding
  conf.run[0].conv_stride = 0x202;  // bits [7:0] = X stride, bits [15:8] = Y stride
  conf.run[0].conv_dilation = 0x0;  // bits [7:0] = X dilation, bits [15:8] = Y dilation
  conf.run[0].pool_enable = 1;  // 0 = disabled, 1 = max pooling, 2 = average pooling
  conf.run[0].pool_size = 0x303;  // bits [7:0] = width, bits [15:8] = height
  conf.run[0].pool_stride = 0x202;  // bits [7:0] = X stride, bits [15:8] = Y stride
  conf.run[0].pool_pad = 0x1010101;  // bits [7:0] = left padding, bits [15:8] = right padding, bits [23:16] = top padding, bits [31:24] = bottom padding
  conf.run[0].pool_avg_param = 0x0;  // Must be set to 1/pool_size^2 in FP16 format when using average pooling (average pooling assumes square size)
  conf.run[0].actfunc = 2;  // Activation Function: 0 = None, 1 = Tanh, 2 = Leaky ReLU, 3 = Sigmoid, 4 = PReLU, 5 = ELU, 6 = ReLU6
  conf.run[0].actfunc_param = 0x0;  // Leaky ReLU parameter (NOTE: 0x2E66 is 0.1 in FP16)
  conf.run[0].rectifi_en = 0;  // Rectification, i.e. max(0, x) (NOTE: Can be applied after non-ReLU activation function)
  conf.run[0].lrn = 0x0;  // [0] : 1 = LRN enable, 0 = LRN disable, [1] : 1 = incl. power func, 0 = excl., [8:11] = x^2 scale factor log2

  fpga_layer& layer = get_layer(0);
  layer.type = LT_CONV;
  layer.input_offs = 0;
  layer.output_offs = 301056;
  layer.output_size = 401408;
  layer.input_dim[0] = 224;
  layer.input_dim[1] = 224;
  layer.input_dim[2] = 3;
  layer.input_dim_size = 3;
  layer.output_dim[0] = 56;
  layer.output_dim[1] = 56;
  layer.output_dim[2] = 64;
  layer.output_dim_size = 3;
  layer.is_output = false;
  layer.is_f32_output = false;
  layer.is_input_hw_layout = false;
}//end of  Layer_0
```

The configuration is done by setting simple data structure and corresponding fields. For convolution and fully connected, the data structures are defined in the `dv-user-driver/include/dmp_dv_cmdraw_v0.h` and called `dmp_dv_cmdraw_conv_v0` and `dmp_dv_cmdraw_fc_v0` respectively.

The `fpga_layer` struct defines information of converted network. See [Layer data structure](Network-API#layer-data-structure) for detailed documentation.

To use the actual generated network, one needs to include it in an custom application, which handles the input (typically reading an image) and output, i.e. what to do with the network output. Inside the application, the DV core and the network should be initialized, using the following functions:

```CPP
#include "CaffeGoogLeNet_gen.h"
// Define and initialize the network object
CCaffeGoogLeNet network;
if (!network.Initialize())
  return -1;
if (!network.LoadWeights(FILENAME_WEIGHTS))
  return -1;
// Get input buffer address
void* ddr_buf_a_cpu = network.get_network_input_addr_cpu();
// Copy image data to input buffer
memcpy(ddr_buf_a_cpu, imgProc, IMAGE_W * IMAGE_H * 3 * 2);
// Running the network
network.RunNetwork();
// Get the result
std::vector<float> networkOutput;
network.get_final_output(networkOutput);
```

Note: some networks may have more than one output buffers. In this case, one need to pass the index as the secondary parater to `get_final_output()` method, as follows:

```CPP
// Get number of network output layers
count = network.get_output_layer_count();
//...
network.get_final_output(networkOutput, index);
```

The generated doxygen document will also give informations of index and output buffer mapping.