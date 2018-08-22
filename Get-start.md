## Environment Setup

First, One needs to install Python with version >= 3.6 to run the CNN model conversion tool.  
And the following modules are also needed: `numpy`, `protobuf`, `h5py` and `opencv-python`.  
One can install these modules by the following command:  
```python -m pip install numpy protobuf h5py opencv-python```

To compile the user space driver and applications, One needs to install arm cross compiler.
* For Xilinx FPGA, Please follow the instructions on this site: http://www.wiki.xilinx.com/Install%20Xilinx%20Tools
* For Arria10 FPGA,  Please follow the instructions on this site: https://rocketboards.org/foswiki/Documentation/A10SGMIIRDV160CompilingLinuxKernel

## Adjust Makefiles

Please edit `env.mk` in the root of the SDK.  
These variables needed to be set to reference your cross compiler: `ARMGCC`, `GCC`, `GPP`.  
`BDDEF` should be set to `DMP_ZC706` on Xilinx FPGA, and to `DMP_ARRIA10` on Arria10 FPGA.

## Build

Just type `make` in the root folder will compile the driver, the utility library and all demo applications in the SDK.  
To make the individually, run `make` in their corresponding sub-folders.

## Run on FPGA

Copy the executable to the SD card, and also the corresponding weight file should also be copied.  
Currently weight files are not included in the repository. Please run the CNN model conversion tool to generate them.