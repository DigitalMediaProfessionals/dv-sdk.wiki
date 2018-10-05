## Environment Setup

### Python
The conversion tool is written as Python script, so one needs to install Python run-time to run them. For convenience, the Python run-time and required modules are pre-installed on the distributed SD card images.

### Build tools
The distributed SD card images already contains GCC tool chain, so one can build drivers and applications directly on the board.

## Board setup
See [board specific instructions](Board-specific-instructions) for instructions to setup the FPGA board.

## Create Boot-able SD Card
See [create boot-able SD card](Create-boot-able-SD-card) for instructions to create SD card to boot the FPGA.

## Connect to the FPGA
Open a terminal and connect to the FPGA board. One way to connect to it is described in [Connecting FPGA to PC](Connecting-FPGA-PC) page.

After the FPGA board is turned on, The default username and password to login to the system is `ubuntu`:`ubuntu`.

## DV SDK folder
In the distributed SD card images, the DV SDK folder named `dv-sdk` is already there under the home folder.
The DV SDK sturcture is describe in [this page](SDK-structure).
The following steps will assume one is currently in the home folder.

## Build

Just type `make` in the SDK root folder will build the driver, the utility library and all demo applications in the SDK.
```console
$ cd dv-sdk
$ make
```
To build them individually, run `make` in their corresponding sub-folders.  
For example, to build sample applications:
```console
$ cd dv-sdk/application
$ make
```

## Run on FPGA

The previous step will build all sample application binaries under `dv-sdk/application/bin`.
The corresponding weight files needs to be put in the same folder (`*_weights.bin` files). If there are no weight files then one needs to run the conversion tool to generate them.

For example, to generate the weight file for `CaffeMobileNet` application, run this command:
```console
$ cd dv-sdk/tool
$ python convertor.py ../application/model/caffe_mobilenet.ini
```

Then one can execute the sample applications to verify the SDK is correctly setup.

For example, to run the Caffe MobileNet sample application, run this command:
```console
$ cd dv-sdk/application/bin
$ sudo ./CaffeMobileNet
```