**NOTE:** Tensorflow support is still in **ALPHA**. One can try it but DMP provides no support or warranty of the usage. Also Tensorflow support will be only on ZIA C3 module. There is no plan to support Tensorflow on ZIA C2 module.

# Install
Tensorflow ALPHA release is provided as a python pip package.
Please download it from the DMP server with the following command:
```console
$ TODO: write download command here
```
Then use the following command to install it:
```console
$ sudo python3 -m pip install tensorflow-1.13.1-cp36-cp36m-linux_aarch64.whl
```

# Run
After Tensorflow is installed, one can try to run networks to get inference results.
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
Currently, only the following layers are supported:
```
TODO
```
