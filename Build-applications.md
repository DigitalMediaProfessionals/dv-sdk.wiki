Compilation of the example applications can be done directly on AI FPGA module (referred to as *MODULE*).

For this, log in to MODULE (via ssh, serial console or with physical keyboard and monitor),
then navigate to dv-sdk/application folder:
```bash
$ cd ~/dv-sdk/application
```
and execute make:
```bash
$ make
```
The resulting binaries will be put to ~/dv-sdk/application/bin folder.

### Cross-compiling

For cross compiling the compiler for the target CPU is required.
The best was is to use Ubuntu of the same version as on MODULE: 18.04 (16.04 works also).
1. Install cross-compiler on the host machine:
```bash
$ sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
```
2. Get DV SDK from GitHub: (Or copy the dv-sdk folder from the MODULE.)
```bash
$ git clone https://github.com/DigitalMediaProfessionals/dv-sdk --recurse-submodules
```
3. Copy required libraries from MODULE. One can use the `scp` command if the MODULE is connected to ether net:
```bash
$ scp ubuntu@ai_fpga_module:/usr/lib/libagg.a dv-sdk/application/common/lib/
$ scp ubuntu@ai_fpga_module:/usr/lib/libdmpdv.so dv-sdk/dv-user-driver/
```
4. Execute make:
```bash
$ cd dv-sdk/application
$ make
```
NOTE: Depending on the cross-compiler, additional steps might be needed, such as copying cross-compiler runtime libraries to MODULE, or use static linking. Common compiling option can be changed in [dv-sdk/env.mk](https://github.com/DigitalMediaProfessionals/dv-sdk/blob/master/env.mk).
