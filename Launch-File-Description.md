Launch files are the core means of interacting with the ArcLaunch program itself.

## Simplest Possible Launch File
The *simplest launch file that won't cause an error from it's interpretation is provided below.

### simple.xml
>    &lt;?xml version="1.0"?&gt;
>    &lt;launch name="simple_launch" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launch.xsd"&gt;
>    &lt;/launch&gt;

## Single Executable Launch File
This launch file and the shell command following it are essentially equivalent

### single.xml
>    &lt;?xml version="1.0"?&gt;
>    &lt;launch name="single_executable" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://matt5sen3.com/launch.xsd"&gt;
>      &lt;node name="ls_node" xsi:type="executable_t"&gt;
>        &lt;path os="linux" absolute="true"&gt;
>          &lt;directory>bin&lt;/directory&gt;
>          &lt;directory>ls&lt;/directory&gt;
>        &lt;/path&gt;
>      &lt;/node&gt;
>    &lt;/launch&gt;

### equivalent shell command
>    ls

*Conceptually the simple launch file should not do anything but due to a bug (v1.0.0), this launch file causes a segfault.