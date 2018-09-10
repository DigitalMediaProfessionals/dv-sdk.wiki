## Environment Setup

### Python
First, One needs to install Python with version >= 3.6 to run the CNN model conversion tool.  
And the following modules are also needed: `numpy`, `protobuf`, `h5py` and `opencv-python`.  
One can install these modules by the following command:  
```python -m pip install numpy protobuf h5py opencv-python```

### Build tools
The distributed SD card images contains GCC, so one can build drivers and applications directly on the board.

## Build

Just type `make` in the SDK root folder will compile the driver, the utility library and all demo applications in the SDK.
```console
$ cd dv-sdk
$ make
```
To make them individually, run `make` in their corresponding sub-folders.  
For example, to make applications:
```console
$ cd dv-sdk/application
$ make
```

## Run on FPGA

The previous step will build all sample application binaries under `dv-sdk/application/bin`.
and also the corresponding weight file should also be copied.  
Currently weight files are not included in the repository. Please run the CNN model conversion tool to generate them.