The Standalone MockTCPServer offers identical functionality to the in-process component, with the advantage of packaging MockTCPServer in one, easily to deploy, executable JAR file. This allows the Standalone MockTCPServer to be used for "black-box" testing environments, even when the source code being tested is not available. 

Download the Standalone MockTCPServer from [here](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22MockTCPServer-Standalone%22) and execute it at the command line (change the version number to represent the version you are using):

        java -jar MockTCPServer-Standalone-1.3.0.jar

The Standalone MockTCPServer help can be displayed as follows:

        java -jar MockTCPServer-Standalone-1.3.0.jar --help
        usage: MockTCPServer
         -?,--help         print these usage instructions and exit.
         -h,--help         print these usage instructions and exit.
         -p,--port <arg>   use this port instead of the default one, or the one
                           specified in the configuration file.
         -v,--version      print product version and exit.

