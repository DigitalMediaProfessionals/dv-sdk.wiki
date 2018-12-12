To compile the shared library for User-Space Driver:
1. Log in to a AI FPGA module
2. Navigate to the User-Space Driver source folder:
```
$ cd ~/dv-sdk/dv-user-driver
```
3. Compile:
```
$ make -j4
```
4. Install the shared library and header files to system folders:
```
$ sudo make install
```
