Launch files are the core means of interacting with the ArcLaunch program itself.

## Simplest Possible Launch File
The *simplest launch file that won't cause an error from it's interpretation is provided below.

### simple.xml
    <?xml version="1.0"?>
    <launch name="simple_launch" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launch.xsd">
    </launch>

## Single Executable Launch File
This launch file and the shell command following it are essentially equivalent

### single.xml
    <?xml version="1.0"?>
    <launch name="single_executable" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sen3.com/launch.xsd">
      <node name="ls_node" xsi:type="executable_t">
        <path os="linux" absolute="true">
          <directory>bin</directory>
          <directory>ls</directory>
        </path>
      </node>
    </launch>

### equivalent shell command
>    ls

*Conceptually the simple launch file should not do anything but due to a bug (v1.0.0), this launch file causes a segfault.