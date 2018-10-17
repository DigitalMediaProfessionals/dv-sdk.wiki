Since deep Learning is currently a rapid research area, not all types of layers can be supported by the DV hardware. The tool and driver can support some standard layer like SoftMax in software, but there are still lots of layers not supported by the tool. In this chapter, the steps of how to add custom layer supports to the DV framework will be given.

## Overview
In order to support custom layers, one needs to follow these steps:

1. Make sure the original network data file contains all required parameters. Implementation of non-standard layers in CNN frameworks may not store all necessary parameters to the network. Section [export custom layer parameters](Export-custom-layer-parameters) will describe how to export all parameters to the network data file for the Keras framework.

2. Implement custom layer definition script and pass it to the conversion tool. In order for the tool to recognize these custom layers, one needs to write simple Python script to tell the tool how to determine the output dimensions and what parameters needed to be exported by the tool. Section [custom layer definition script](Custom-layer-definition-script) will provide detailed information.

3. Implement custom layer callback function for the FPGA network class to call when running the network. The tool will generate custom layer definition and store all parameters in the generated source code. When the network is run, the FPGA network class framework will call the callback function of corresponding custom layer type while executing for those custom layers. One needs to implement the callback functions and section [runtime custom layer implementation](Runtime-custom-layer-implementation) will describe the interfaces provided by the network class to help one implement these functions.

Currently only the network originally using Keras framework can have custom layer supports. It is because the Caffe framework uses the Protobuf format, which is not that easily extended by the tool.

The following sections in this chapter will also describe how to support the `PriorBox` layer in SSD networks as an example to how to add custom layer support.