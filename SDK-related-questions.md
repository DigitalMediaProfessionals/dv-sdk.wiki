# FAQ lists
1. [How to login to the system (username/password)?](#how-to-login-to-the-system-usernamepassword)
2. [Can I cross compile the drivers and applications on my host PC?](#can-i-cross-compile-the-drivers-and-applications-on-my-host-pc)

## How to login to the system (username/password)?
Ans: The default user account ans password is `ubuntu`:`ubuntu`. 

## Can I cross compile the drivers and applications on my host PC?
Ans: Yes, one can by install cross tools by following one of the instructions below. Then modify the `env.mk` in the root folder to update the path of cross compilers, and run `make`. **NOTE**: Cross compile is not supported by DMP.
* For Xilinx FPGA, Please follow the instructions on this site: http://www.wiki.xilinx.com/Install%20Xilinx%20Tools
* For Intel FPGA,  Please follow the instructions on this site: https://rocketboards.org/foswiki/Documentation/A10SGMIIRDV160CompilingLinuxKernel

