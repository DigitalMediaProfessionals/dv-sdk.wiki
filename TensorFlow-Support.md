**NOTE:** TensorFlow support is still in **ALPHA**. One can try it but DMP provides no support or warranty of the usage. Also TensorFlow support will be only on ZIA C3 module. There is no plan to support TensorFlow on ZIA C2 module.

# Install
TensorFlow ALPHA release is provided as a python pip package.
Please use the following command to download and install it from the DMP server:
```console
$ sudo apt install python3-h5py
$ sudo python3 -m pip install https://zia-download.dmprof.com/tensorflow/alpha/tensorflow-1.13.1-cp36-cp36m-linux_aarch64.whl
```
One needs to use your username and password for `zia-download@dmprof.com` to answer authentication info in the above command.
The username and password is the same as one of for the DMP APT repository.

If there is error about pip module not installed, please run the following command to install pip first:
```console
$ sudo apt install python3-pip
```

# Run
After TensorFlow is installed, one can try to run networks to get inference results.
For ALPHA release, only YOLOv3-tiny and ResNet50 networks are tested and verified.

To quickly test YOLOv3-tiny, update the DV SDK by following instructions in [this page](https://github.com/DigitalMediaProfessionals/dv-sdk/wiki/Update-SDK-or-Add-New-DMP-Packages). The demo application is in the `tf-alpha` branch. To run it, use the following commands:
```console
$ cd dv-sdk/application
$ git checkout tf-alpha
$ cd YOLOv3TF
$ ./YOLOv3TF.py --image-dir ../bin/images_yolo/XPT/
```
It will process all images inside `bin/images_yolo/XPT` and put the results in the `output` folder. (This will take some time to process all images.)

# **Limitations in alpha release**
* Currently only YOLOv3-tiny and ResNet50 networks are tested so other networks may not work properly.
* Not all layers are converted, some are still handled by CPU instead of by AI Processor so the performance is still slow.