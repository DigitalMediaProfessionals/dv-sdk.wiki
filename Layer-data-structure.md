The `fpga_layer` struct is defined in `application/common/include/dmp_network.h` as following data structure:
```CPP
enum layer_type {
  LT_INPUT,
  LT_CONV,
  LT_FC,
  LT_FLATTEN,
  LT_CONCAT,
  LT_COPY_CONCAT,
  LT_SOFTMAX,
  LT_CUSTOM,
};

typedef void (*run_custom_callback_proc)(fpga_layer& layer, void *custom_param, uint8_t *io_ptr);

struct fpga_layer {
  layer_type type;
  std::string name;
  union {
    dmp_dv_cmdraw_conv_v0 conv_conf;
    dmp_dv_cmdraw_fc_v0 fc_conf;
    int softmax_axis;
    struct {
      int input_layer_num;
      fpga_layer **input_layers;
    };
    struct {
      run_custom_callback_proc custom_proc_ptr;
      void *custom_param;
    };
  };
  size_t input_offs;
  size_t output_offs;
  size_t output_size;
  int input_dim[3];
  int input_dim_size;
  int output_dim[3];
  int output_dim_size;

  bool is_output;
  bool is_f32_output;
  bool is_input_hw_layout;

  dmp_dv_cmdlist *cmdlist;
  int cmdlist_pos;
  int cmdlist_size;
};
```

### `enum layer_type`
Enum of the layer type. Currently the tool generate these layer types:
* `LT_INPUT` Input Layer
* `LT_CONV` Convolution layer. Note that pooling and batched normalization are merged into convolution layer in FPGA
* `LT_FC` Fully connected layer
* `LT_FLATEN` Flatten layer. This layer will only be generated if necessary.
* `LT_CONCAT` Concatenate layer. Generated only for preserving layer connection information
* `LT_COPY_CONCAT` Copy concatenate layer that actually need to be copied to work around FPGA buffer layout constraints.
* `LT_SOFTMAX` Softmax layer.
* `LT_CUSTOM` Custom layer. Will be generated only when one provides additional custom layer definition to the tool. See [Custom layer](Custom-layer-definition-script) for detail

### `struct fpga_layer`
Contains converted layer information for FPGA. The documentation of each member is as follows:
* `layer_type type` Type of the layer
* `std::string name` Name of the layer
* `dmp_dv_cmdraw_conv_v0 conv_conf` For convolution layer, contains config data for FPGA
* `dmp_dv_cmdraw_fc_v0 fc_conf` For fully connected layer, contains config data for FPGA
* `int softmax_axis` For softmax layer, the axis where the softmax should be applied
* `int input_layer_num` For copy concatenate layer, number of input layers
* `fpga_layer **input_layers` For copy concatenate layer, pointer array of input layers
* `run_custom_callback_proc custom_proc_ptr` For custom layer, function pointer to the software implementation function
* `void *custom_param` For custom layer, pointer to the parameter that will be passed to the above function when this layer is executed
* `size_t input_offs` Offset for an input from the base of the input/output buffer
* `size_t output_offs` Offset for an output from the base of the input/output buffer
* `size_t output_size` Size of the output in bytes
* `int input_dim[3]` Input dimensions
* `int input_dim_size` Length of input dimension vector
* `int output_dim[3]` Output dimensions
* `int output_dim_size` Length of output dimension vector
* `bool is_output` Indicates if the layer is output layer
* `bool is_f32_output` Indicates if the output is in 32-bit float format
* `bool is_input_hw_layout` Indicates if the input is using FPGA layer layout
* `dmp_dv_cmdlist *cmdlist` Command list containing this layer, can be NULL. See [driver interface](Driver-interface) for more detail
* `int cmdlist_pos` Position of this layer in the command list
* `int cmdlist_size` Size of the command list