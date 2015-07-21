> Warning: Only under rare circumstances is it preferable to implement the HTTP specification 
> yourself. Don't take this as an example of the best way to create a website, it's more a useful hack
> to demonstrate the power afforded by ArcLaunch. A well designed HTTP Server may be possible to implement
> using ArcLaunch but that is not what is presented here. 

Much of the time users won't want to download a specialized client in order to use your application. Providing a web interface instead can simplify things for the user. As an example I'll demonstrate a means to implement a simple HTTP server using Arclaunch that serves a page that presents a form that the user can use to upload a gzip file to be unzipped.

### remote_gunzip.xml
    <?xml version="1.0"?>
    <launch name="remote_gunzip_application" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launchV1.0.xsd"
      xsi:type="socket_node_t"
      address="localhost"
      service="8320">
      <node name="header_process_gunzip" xsi:type="sequence_node_t">
        <node name="header_process" xsi:type="script_t">
          <path os="linux" absolute="false">
            <directory>header_handler.pl</directory>
          </path>
        </node>
        <node name="gunzip" xsi:type="executable_t">
          <path os="linux" absolute="true">
            <directory>usr</directory>
            <directory>bin</directory>
            <directory>gunzip</directory>
          </path>
        </node>
      </node>
      <socket from="ps_executable" to="socket" />
    </launch>

### header_handler.pl
    TODO CREATE AND TEST header_handler.pl

*Conceptually the simple launch file should not do anything but due to a bug (v1.0.0), this launch file causes a segfault.