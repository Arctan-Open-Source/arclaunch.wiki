> WARNING: I haven't tested everything in this page yet  
> The first three examples are tested to run using v1.0.1

Launch files are the core means of interacting with the ArcLaunch program itself.

## Simplest Possible Launch File
The *simplest launch file that won't cause an error from it's interpretation is provided below.

### simple.xml
    <?xml version="1.0"?>
    <launch name="simple_launch" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launchV1.0.xsd">
    </launch>

This provides a look at the basics of the structure of a launch file. The XML declaration is more or less standard across XML files and doesn't provide much information beyond use of XML version 1.0. The root element "launch" will always be the same in launch files.

### The Launch Element
The name attribute of launch is not currently used but is an artefact of launch descending from the general node tag which requires a name attribute. Without the name attribute XML validation fails. 

The xmlns:xsi attribute is necessary in order to allow XML polymorphism and validation. The xmlns:xsi attribute will always be present and until that specification is updated will not need to be changed.

The xsi:noNamespaceSchemaLocation attribute is required to locate the specification file used to validate the launch file. This attribute can be changed to a local file, and should be if working with a development version. Note that when storing the XSD specification file on a remote server the major and minor version of ArcLaunch using that specification should be included with a capital "V" immediately before the file extension.

### A Note on the Namespace Schema Location
If these examples are examined in the repository in the examples directory two important facts about the launch files are noticeable. First, the file names have ".in" appended after the XML extension. Second, the namespace schema location is set to "@ARCLAUNCH_XML_SCHEMA@". The reason for this is that the examples in the repository need to be configured using cmake before use. The cmake configure process replaces the @TAG@ with the local path to the XSD specification as installed. To configure these examples, run these commands starting from the base directory of the example after installing arclaunch:

    mkdir build
    cd build
    cmake ..
    cd ..
    arclaunch build/xml/launch.xml

## Single Executable Launch File
This launch file and the shell command following it are essentially equivalent

### single.xml
    <?xml version="1.0"?>
    <launch name="single_executable" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launchV1.0.xsd">
      <node name="ls_node" xsi:type="executable_t">
        <path os="linux" absolute="true">
          <directory>bin</directory>
          <directory>ls</directory>
        </path>
      </node>
    </launch>

### equivalent shell command
>    ls

Adding the node tag, of which there can be as many or as few as desired, instructs ArcLaunch to start an executable or, as will be seen later, create a subgroup of executables. The polymorphic type of the node is the means by which this decision is made.

### The Node Element
The xsi:type attribute specifies that the polymorphic type of the node is executable_t, a binary executable node. Some other possible types are script_t, launch_t, socket_node_t, and sequence_node_t but they'll be discussed later.

As mentioned above, all nodes are required to have a name in order to validate correctly even if, as in this case, the name isn't used for anything. This becomes more important once linkage between programs is introduced.

Executable and script nodes contain path tags to indicate the location of the script or executable file that the node represents.

### The Path Element
Path elements have a boolean absolute attribute and an enumerated os attribute. The os attribute can have the values linux, unix, mac os x, or ms windows. The os attribute should always be set to "linux" until later patch versions that should support different operating systems.

The absolute attribute refers to the file system. If set to false the path will be interpreted relative to the directory that ArcLaunch is run from.

The directory tags contain the path to the final executable with system dependent directory separators inserted. On a Unix-like operating system the resulting path will be the contents of the directory tags joined with forward-slashes. Since the path is absolute in this example the resulting path is "/bin/ls".

Multiple path tags can be provided and the first path that matches the os that can be successfully executed will be executed. If no usable path is provided an exception is thrown and ArcLaunch will quit.

Looking at all of this head-on, ArcLaunch seems like a lot of work for nothing, but generally the task should be more complex.

## A More Practical Example

As an example of a more complex case that can be simplified by use of ArcLaunch: say an application required remotely monitoring the processes a user is running. Reading this with existing tools may be possible but isn't immediately obvious.

### read_ps.xml
    <?xml version="1.0"?>
    <launch name="read_ps_application" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:noNamespaceSchemaLocation="http://matt5sean3.com/launchV1.0.xsd"
      xsi:type="socket_node_t"
      address="localhost"
      service="8320">
      <node name="ps_executable" xsi:type="executable_t">
        <path os="linux" absolute="true">
          <directory>bin</directory>
          <directory>ps</directory>
        </path>
        <arg>-a</arg>
      </node>
      <socket from="ps_executable" to="socket" />
    </launch>

Run read_ps.xml using arclaunch with the --persist switch and any socket client that connects on port 8320 will receive the output of the "ps -a" command.

### Using the --persist switch
The persist switch essentially prevents the launch file from exiting as quickly as it possibly can. This isn't necessary in most cases but for applications involving sockets it's necessary to prevent the program from exiting too early. However, this requires having an external means to tell the application to finish. A named pipe is created at "/tmp/launch_fifo" if arclaunch is started with the --persist switch which tells ArcLaunch to exit cleanly when written to. Using Ctrl-c is also an option but interrupts incomplete operations causing left over problems.

### A simple client

The code for a simple client that echoes the information read off of this example is provided below and should compile on Posix compliant systems such as GNU/Linux.

### client.c
    #include <unistd.h>
    #include <sys/types.h>
    #include <sys/socket.h>
    #include <netinet/ip.h>
    #include <netdb.h>
    #include <string.h>
    #include <sys/select.h>
    
    #define BUFFER_SIZE 512
    
    void write_err_msg(const char* msg) {
      write(STDERR_FILENO, msg, strlen(msg));
    }
    
    void checkpoint() {
      write(STDERR_FILENO, "CHECK\n", 6);
    }
    
    int main(int argc, char** argv) {
      int fd, nfds, gai_result, con_result, hasData;
      ssize_t nread, nwrite;
      const char *input_err_msg = "node and service must be provided\n",
        *read_err_msg = "An error occurred while reading\n",
        *select_err_msg = "An error occurred while waiting\n",
        *write_error_msg = "An error occurred while writing\n",
        *gai_err_msg = "An error occurred while interpretting the service\n",
        *con_err_msg = "An error occurred while connecting to the service\n";
      struct addrinfo *info, hints = {
        0, // AI_FLAGS
        AF_UNSPEC, // AI_FAMILY, IPv4 or IPv6
        SOCK_STREAM, // AI_SOCKTYPE
        0,    // AI_PROTOCOL
        0,    // AI_ADDRLEN, must be 0
        NULL, // AI_ADDR, must be null
        NULL, // AI_CANONNAME, must be null
        NULL  // AI_NEXT, must be null
      };
      struct timeval t, r = {
        0,  // tv_sec
        100000 // tv_usec, 100ms
      };
      char buffer[BUFFER_SIZE];
      fd_set fds;
      if(argc < 3) {
        write_err_msg(input_err_msg);
        return 1;
      }
      // getaddrinfo
      gai_result = getaddrinfo(argv[1], argv[2], &hints, &info);
      if(gai_result) {
        write_err_msg(gai_err_msg);
        write_err_msg(gai_strerror(gai_result));
        write_err_msg("\n");
        return 1;
      }
      // try connecting to the lowest returned service
      fd = socket(AF_INET, SOCK_STREAM, 0);
      con_result = connect(fd, info->ai_addr, info->ai_addrlen);
      if(con_result < 0) {
        // An error occurred
        write_err_msg(con_err_msg);
        return 1;
      }
      freeaddrinfo(info);
      // Listen for everything
      // Give 500ms to time out
      t = r;
      FD_ZERO(&fds);
      FD_SET(fd, &fds);
      while(nfds = select(fd + 1, &fds, NULL, NULL, &t)) {
        if(nfds < 0) {
          // A select error occurred
          write_err_msg(select_err_msg);
          return 1;
        }
        hasData = FD_ISSET(fd, &fds);
        FD_ZERO(&fds);
        if(hasData) {
          nread = read(fd, buffer, BUFFER_SIZE);
          if(nread < 0) {
            write_err_msg(read_err_msg);
            return 1;
          }
          nwrite = write(STDOUT_FILENO, buffer, nread);
          if(nwrite < 0) {
            write_err_msg(write_error_msg);
            return 1;
          }
          if(nread == 0) {
            close(fd);
          } else {
            FD_SET(fd, &fds);
          }
        }
        t = r;
      }
      close(fd);
      return 0;
    }

## An HTTP Example

Extending this example, the output of almost any text based command line utility can be accessed through an HTTP interface by handling the HTTP header with one script then passing the connection on to that command line utility.

Specifically, this example will allow uploading a gzipped file, unzipping it server side, and downloading the unzipped version.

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