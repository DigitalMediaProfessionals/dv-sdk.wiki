This tutorial use [this repository](https://github.com/DigitalMediaProfessionals/dv-tutorial) to demonstrate how to port a CNN model. One can get it using the following command:
```console
$ git clone https://github.com/DigitalMediaProfessionals/dv-tutorial
```
This tutorial introduces how to port a Caffe network to AI FPGA module (referred to as *the module*) with DV, using a network definition file `deploy.prototxt` and a network weight file `bvlc_googlenet.caffemodel` in [the Caffe repository](https://github.com/BVLC/caffe/tree/master/models/bvlc_googlenet).

Please setup the FPGA environment according to [Quick Start](Quick-Start) in advance.
Hereafter, it is assumed that DV SDK is installed under `~/dv-sdk/` and you are in `~/dv-tutorial/` in your PC and the module.

# Export Network
Export your network.
For how to export, see [this page](Input-Files-to-the-DMP-tool#exporting-network-from-dl-framework).
In this tutorial, we use `deploy.prototxt` and `bvlc_googlenet.caffemodel` instread of your network.

# Convert Network
We use [the DMP tool](Network-Convertor) for converting the network.
Please do the conversion on a PC because resources on the module is limited.
For setup for the tool, please refer to [this page](Environment-setup).

At first, please put `deploy.prototxt` and `bvlc_google.caffemodel` under `~/dv-tutorial`.

The tool requires a configuration file.
Please create a configuration file `tool.ini` with a below content.
(Configuration in `tool.ini` is minimum. For more functionalities, see [Input Files to the DMP tool](Input-Files-to-the-DMP-tool).)

```ini
; tool.ini
; This file is configuration for DMP tool

[INPUT]
name = CaffeGoogLeNet                     ; 
origin = CAFFE                            ; original deep learning framework
definition = deploy.prototxt              ; network definition file
data = bvlc_googlenet.caffemodel          ; network weight file

[OUTPUT]
output_folder = ./     ; Output folder is under a directory where this .ini file exists
generate_source = 1
```

After this you convert the network by the next command.
```console
$ python3 ~/dv-sdk/tool/convertor.py tool.ini
```

Then source code of the DV network (`CaffeGoogLeNet_gen.cpp` and `CaffeGoogLeNet_gen.h`) and weight file (`CaffeGoogLeNet_weights.bin`) is created under `CaffeGoogLeNet`.
Current directory composition must be as below.
(The generated files have a prefix as the same as a string specified in `name` field of `tool.ini`.)
```console
$ tree
.
|-- CaffeGoogLeNet                    # generated directory
|   |-- CaffeGoogLeNet_gen.cpp        # source code of the DV network
|   |-- CaffeGoogLeNet_gen.h          # source code of the DV network
|   |-- CaffeGoogLeNet_weights.bin    # weight file of the DV network
|-- bvlc_googlenet.caffemodel
|-- deploy.prototxt
|-- tool.ini
```

# Write Application Code for DV
Let's create an application using the DV network.
This section explains how to use the DV network by referring to a sample program for simplicity.
The sample program simply shows object classes for images specified in command line arguments.
Please see [sample code](https://github.com/DigitalMediaProfessionals/dv-tutorial/blob/master/main.cpp) after this and put files in [tutorial repository](https://github.com/DigitalMediaProfessionals/dv-tutorial) under `~/dv/tutorial/`.

## overview
A flow of the sample program is as below.
1. Initialize network.
2. For each image files
     1. read and preprocess image
     2. pass the preprocessed data to the network and execute it
     3. get and output a result from the network

## Initialzie network
`init_net()` initializes the network.
This step initializes the network, loads network weight, commit the network and get memory address for network input.
```cpp
int init_net(CCaffeGoogLeNet &net, void **input_addr)
{
	if(!net.Initialize()){
		cerr << "fail to initialize network" << endl;
		return -1;
	}
	if(!net.LoadWeights("CaffeGoogLeNet/CaffeGoogLeNet_weights.bin")){
		cerr << "fail to load weight" << endl;
		return -1;
	}
	if(!net.Commit()){
		cerr << "fail to commit network" << endl;
		return -1;
	}
	*input_addr = net.get_network_input_addr_cpu();
	return 0;
}
```

## read and preprocess image
`read_and_preprocess_image()` reads and preprocesses an image.
NOTE the following points when preprocessing an image for DV network.
* transpose an image. [This page](Network-input-output-layout) shows the reason.
* cast an image to FP16 because an input type of DV network is FP16.
* normalize an image according to your network.
```cpp
// preprocessing
void preproc_image(const uint8_t *src, __fp16 *dst, size_t width, size_t height)
{
	for(size_t c = 0; c < width; c++){
		for(size_t r = 0; r < height; r++){
			dst[(c * height + r) * 3 + 0] = (__fp16)(src[(r * width + c) * 3 + 0] - 128);
			dst[(c * height + r) * 3 + 1] = (__fp16)(src[(r * width + c) * 3 + 1] - 128);
			dst[(c * height + r) * 3 + 2] = (__fp16)(src[(r * width + c) * 3 + 2] - 128);
		}
	}
}
``` 

## Execute DV Network
To execute a DV network, we call `RunNetwork()`.
Writing an input data to a memory region for DV network input, which we get in advance, passes the data to a network.
```cpp
                // input image and run network
		memcpy(net_input_addr, input_buf, width * height * 6);
		if(!net.RunNetwork()){
			cerr << "fail to run network" << endl;
			ret = -1;
			goto fin_loop;
                }
``` 

## Get A Result from The Network
We get a result of a DV network by `get_final_output()`.
Finally we post-process the output and utilize that.
```cpp
		// get and output result
		net.get_final_output(output);
　　　　　　　　　cout << img_path << "," << categories[argmax(output)] << endl
```


# Build and Execute Application
Eventually, we build and execute an application.

At first we prepare files required for an application.
Please put files required for the source code generated by the tool and `main.cpp` as below.
```console
$ # copy files the network source depends on 
$ cp ~/dv-sdk/application/common/src/dmp_network.cpp \
  ~/dv-sdk/application/common/include/dmp_network.h \
  ~/dv-sdk/application/common/include/stats.h \
  ~/dv-tutorial/src/
$ # copy file main.cpp depends on
$ cp ~/dv-sdk/application/CaffeGoogLeNet/imagenet_1000_categories.h ~/dv-tutorial/src/
```

Copy `~/dv/tutorial/ to the module and create `main` execution file by `make -j4`.
```console
$ # on the module
$ make -j4
```

After this, execute the program on the module by `sudo bash run.sh`.
`run.sh` predicts classes of images that is used in `~/dv-sdk/application`.
If the output is like the below, the application successed.
```console
$ # on the module
$ sudo bash run.sh
/home/ubuntu/dv-sdk/application/bin/images/img01.jpg , notebook, notebook computer
/home/ubuntu/dv-sdk/application/bin/images/img02.jpg , cup
/home/ubuntu/dv-sdk/application/bin/images/img03.jpg , airliner
/home/ubuntu/dv-sdk/application/bin/images/img04.jpg , Granny Smith
/home/ubuntu/dv-sdk/application/bin/images/img05.jpg , bald eagle, American eagle, Haliaeetus leucocephalus
/home/ubuntu/dv-sdk/application/bin/images/img06.jpg , coil, spiral, volute, whorl, helix
/home/ubuntu/dv-sdk/application/bin/images/img07.jpg , baseball
/home/ubuntu/dv-sdk/application/bin/images/img08.jpg , baseball
/home/ubuntu/dv-sdk/application/bin/images/img09.jpg , basketball
/home/ubuntu/dv-sdk/application/bin/images/img10.jpg , folding chair
...
```
