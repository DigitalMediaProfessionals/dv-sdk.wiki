The basic stages of the convertor tool is shown in the following image:

![Tool architecture](img/tool_arch.png)

The tool converts the input network into internal format, and then will do an analysis on the network.
It will try to merge nodes to the same layer as consequent runs. Current implementation do the
analysis based on heuristic rules, so the results may not be perfect yet.