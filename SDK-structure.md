### The SDK package structure is as follows:
<pre>
<SDK package root>
+---application            : Source code of sample applications
|   +---bin                : Output folder of built executables
|   |   +---images         : Test images for ImageNet type samples
|   |   \---images_yolo    : Test images for YOLOv3 sample
|   +---common             : Rendering utility library
|   +---model              : Test CNN models definitions and weights
|   +---CaffeGoogLeNet     : Source code of Caffe GoogLeNet sample
|   +---CaffeGoogLeNetCam  : Source code of camera version of Caffe GoogLeNet sample
|   +---CaffeMobileNet     : Source code of Caffe MobileNet sample
|   +---CaffeSqueezeNet    : Source code of Caffe SqueezeNet sample
|   +---KerasGoogLeNet     : Source code of Keras GoogLeNet sample
|   +---KerasMobileNet     : Source code of Keras MobileNet sample
|   +---KerasSqueezeNet    : Source code of Keras SqueezeNet sample
|   +---SegNetBasic        : Source code of SegNetBasic sample
|   +---YOLOv3             : Source code of YOLOv3 sample
|   \---YOLOv3Camera       : Source code of camera version of YOLOv3 sample
+---dv-fb-driver           : Source code of DMP PDC fbdev kernel driver
+---dv-kernel-driver       : Source code of DMP DV core kernel driver
+---dv-user-driver         : Source code of DMP DV core user space driver
\---tool                   : Network conversion Python scripts
</pre>