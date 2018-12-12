The network convertor tool converts network models and weights from Deep Learning frameworks into the format that our AI FPGA module (reffered to as *the module*) can run.

## Setup
See [Environment setup](Environment-setup) to setup Python environment.
It is recommend to run conversion tools on PC insteads on the module, since the CPU speed and memory size is very limited on the module.

## Run the script

The conversion tool is written in Python. To run the tool, simply type the following commands in console. (See [Input Config](Input-Files-to-the-DMP-tool#configuration-file) for the details of the input config file.)

```console
$ cd tool
$ python convertor.py <path to the input config .ini file>
```

The convertor generates source files of the network, packed weight file and doxygen-related files.
see [Converted network configuration](Converted-network-configuration) for more details.

![Tool architecture](img/tool_arch.png)

The above image shows the basic stages of the convertor tools
The basic stages of the convertor tool is shown in the above image.
The tool converts the input network into internal format, and then will do an analysis on the network.
It will try to merge nodes to the same layer as consequent runs. Current implementation do the
analysis based on heuristic rules, so the results may not be perfect yet.

## DV Core architecture
see [DV Core architecture](Core-architecture) for the detail of DV core.

## Supported Deep Learning framework
Currently the tool supports networks of [Caffe](http://caffe.berkeleyvision.org/) or [Keras](https://keras.io/) frameworks.
See [this page](Supported-layer-types) for supported layer types.
NOTE that the tool cannot convert a network whose input size is not defined.
