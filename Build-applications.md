Compilation of the example applications can be done directly on the board.

For this, log in to the board (via ssh, serial console or with physical keyboard and monitor),
then navigate to dv-sdk/application folder:
```
$ cd ~/dv-sdk/application
```
and execute make:
```
$ make
```


### Below is from original manual, please edit it.
The only thing to do on Linux is to compile the generated source code and the user-defined source
code with the ad-hoc gcc flag options.
```
$ make
```
This command will compile all utility libraries, drivers, and demo applications in one go. Please
modify env.mk in the folder FPGA and set the path to the cross compiler before compile.

The content of env.mk for ZC706 should look like this:
```
ARMGCC =[ Path to Xilinx SDK ]/ gnu/arm/lin/bin
ROOT =[ Path to Xilinx SDK ]/ gnu/arm/lin/arm ¡xilinx ¡linux ¡gnueabi / libc
GPP=$( ARMGCC )/ arm ¡xilinx ¡linux ¡gnueabi ¡g++ ¡static ¡¡sysroot =$( ROOT )
BDDEF = DMP_ZC706
```

The content of env.mk for Arria10 should look like this:
```
ARMGCC =[ Path to Arria10 SDK ]/ bin/
GPP=$( ARMGCC )/ arm ¡linux ¡gnueabihf ¡g++
BDDEF = DMP_ARRIA10
```

To compile each demo application separately, one can runmake in each application’s folder:
```
$ make
```
Result of the compilation is the actual application; in this case `CaffeGoogLeNet`.
To compile the DV700 driver library as well as the utility library separately, one should only go to
the corresponding folder and call the make command to build them:
```
[ user@psim FPGA \ dv700 \src] $ make
[ user@psim FPGA \ common \src] $ make
```