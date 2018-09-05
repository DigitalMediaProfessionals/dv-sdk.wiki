The DV core contains an internal memory and a memory I/O module for handling the memory transfers. The architecture is shown as the following image:

![DV core architecture](img/dv_arch.png)

In addition, it contains 2 core modules for performing the calculation required by neural networks. The first module is Fully Connected, FC for short, where inner products are performed. Usage and configuration, and correspondence between inner product formal definition and HW architecture are straightforward and will be introduced later in this section.

The second module is the Convolutionmodule, CONV for short. The module is the most complex one and is used to evaluate different layer types, including convolution, batch normalization, scale or LRN, then pooling function and finally activation function.

All the challenge of the conversion tool is to map the network definition to the CONV module in a optimal way. As the following image illustrated. As an input, a part of a network contains 3 layers, Convolution, Relu and Poooling layers. The tool, after some analysis, maps those 3 layers to a single CONV layer with ad-hoc configuration in order to be equivalent to initial 3 layers.

![Layer mapping](img/layer_map.png)

**Note:** The CONV module is controlled by a RISC-V based processor, and handles all the memory input/output, the CONV configuration and the overall data flow in during processing. Programming of the processor facility is not available. A static program burned in the firmware is used as the control program.