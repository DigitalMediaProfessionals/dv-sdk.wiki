The debugging tool may be used to identify the presence of errors during the execution of networks on FPGA. It is compatible with Keras based networks. 

The tool executes the network in Keras, and provides sub-layer outputs to match those provided by the FPGA. Corresponding sub-layer networks are also created as part of this process. A visual tool allows comparison of the FPGA and Keras outputs at each layer.


Debugging Tool Installation

The debugging tool is available at the debug_tool a branch of the network conversion tool. [It is available here](https://github.com/DigitalMediaProfessionals/tool/tree/debug_tool).

The debugging tool requires additional components on top of the conversion tool. 
These are:
* [Tensorflow](https://www.tensorflow.org/install/)
* [Keras](https://keras.io/#installation)
* [Bokeh](https://bokeh.pydata.org/en/latest/docs/installation.html)

Please refer to the installation instructions for each.

# Running the Debugging Tool
## Network Conversion, Splitting, and Keras Execution
The debugging tool is used by running the conversion tool with additional command line arguments. These are:
* **--debug 1** : Required. This executes debugging functions
* **-- input_file**: Required. This can be any compatible test image. This should also be run on the FPGA.
* **--r_offs**, **--g_offs**, **--b_offs**: Optional. RGB offsets. These values are the RGB offsets required by the network. Default is 0.
* **--scale**: Optional. Image scale. This is the scale factor required by the network. Default is 1.

example

```console
$dv-sdk> python debug_tool/debug_tool.py application/model/keras_mobilenet.ini –-debug 1 –-input_file image.jpg –-r_offs -127.5 –-g_offs -127.5 –-b_offs -127.5 –-scale 0.0078431
```

This will convert the network to FPGA and output as usual. In addition, a folder will be created inside the debug folder. This contains:
* **keras_networks/** : Folder containing Keras models corresponding to each FPGA node/sub-layer
* **keras_outputs/**  : Folder containing Numpy outputs of each Keras sub-model
* **keras_outputs_float16/**  : Folder containing Numpy outputs of each Keras sub-model

