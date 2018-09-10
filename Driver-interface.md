## Context
To work with the device context must be created first.

### dmp_dv_context* dmp_dv_context_create();
Creates context for working with DV accelerator.

Returns Non-NULL on success, NULL on error.

It is thread-safe.

## Memory management

## Command lists

## General functions
This section contains general information functions.

### const char* dmp_dv_get_version_string();
Returns version string of the driver interface.

Starts with MAJOR.MINOR.SUB for example "0.1.0 Initial release".

It is thread-safe.

### const char* dmp_dv_get_last_error_message();
Returns last error message.

It might return garbage if several functions will fail from multiple threads simultaneously during this function call.