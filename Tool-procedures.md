The basic stages of the convertor tool is shown in the following image:

![Tool architecture](img/tool_arch.png)

The tool converts the input network into internal format, and then will do an analysis on the network.
It will try to merge nodes to the same layer as consequent runs. Current implementation do the
analysis based on heuristic rules, so the results may not be perfect yet.

## Run the script

The conversion tool is written in Python. To run the tool, simply type the following commands in console:

```console
$ cd tool
$ python convertor.py <path to the input config .ini file>
```

See [Input Config](Input-config) for the details of the input config file.
