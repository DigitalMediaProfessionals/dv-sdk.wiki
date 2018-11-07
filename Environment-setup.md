## Install Python on host PC
The Python run-time is already setup in the SD card or the eMMC for the FPGA. But if one wants to run the conversion tool from the host PC, one can also install Python on host PC.

To run the conversion tool, one needs to install Python with version >= 3.6 in order to run.  
One can install latest Python from the [Python official site](https://www.python.org/).

After Python is installed, run this command to install necessary modules:
```console
$ python -m pip install numpy protobuf h5py opencv-python jinja2
```

## Build tools
The distributed SD card images already contains GCC tool chain, so one can build drivers and applications directly on the board.

## Ubuntu login username and password
The default Ubuntu username and password is `ubuntu`:`ubuntu`.

NOTE: DMP strongly recommneds you to change the password immediately.