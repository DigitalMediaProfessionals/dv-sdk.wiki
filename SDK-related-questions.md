# FAQ lists
1. [How to login to the system (username/password)?](#how-to-login-to-the-system-usernamepassword)
2. [Can I cross compile the drivers and applications on my host PC?](#can-i-cross-compile-the-drivers-and-applications-on-my-host-pc)
3. [What layout does the AI processor use for its I/O buffers?](#what-layout-does-the-ai-processor-use-for-its-io-buffers)

## How to login to the system (username/password)?
Ans: The default user account ans password is `ubuntu`:`ubuntu`. 

## Can I cross compile the drivers and applications on my host PC?
Ans: It is possible, please see [this section](Build-applications#cross-compiling) for detail.  
**NOTE: DMP does not support build with cross compile tools.**

## What layout does the AI processor use for its I/O buffers?
Ans: For convolution module it uses DWHC layout. For fully connected module it uses 1D array. Please see [Network input output layout](Network-input-output-layout) for detailed description.
