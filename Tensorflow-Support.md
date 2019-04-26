<!--

**NOTE:** Tensorflow support is still in **ALPHA**. One can try it but DMP provides no support or warranty of the usage. Also Tensorflow support will be only on ZIA C3 module. There is no plan to support Tensorflow on ZIA C2 module.

# Install
First, please follow the steps in [Update SDK or Add New DMP Packages](Update-SDK-or-Add-New-DMP-Packages) to setup apt repository provided by DMP.

Then use the following command to install the ZIA tensorflow package on ZIA C3:
```bash
$ sudo apt install zia-python3-tensorflow-c3
```

# Run
After Tensorflow is installed, one can try to run networks to get inference results.

For example, the following python script loads the `yolov3-tiny.h5` in `dv-sdk/application/model` and perform inference on the network.
```python
import tensorflow as tf
import tensorflow.keras.backend as K
import numpy as np

# Set this flag currently to accelerate execution
K.set_learning_phase(0)

# Load model
model = tf.keras.models.load_model('yolov3-tiny.h5')

# Load data to be inferenced. Here we just initialize an array with all 0's
# Can load actual image data instead
data = np.zeros((1, 320, 320, 3), np.float32)

# Perform inference
result = model.predict(data)

# Do post processing
...
```

# **Limitations in alpha release**
Currently, only the following layers are supported:

-->