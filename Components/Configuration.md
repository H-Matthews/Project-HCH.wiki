# Summary
This page takes an indepth look at the internals of the Configuration class.

### Classes Covered
1. ConfigurationI
2. Configuration

### Class Diagram
[[/images/Simple_Configuration_Diagram.png]]

### In-depth Knowledge

#### Responsibilities
1. Parse Configuration File
    - Needs to be implemented
2. Initialize the Output Directory for Logging
3. Initialize the Global Logger

#### Interaction with Application Object
Currently, the configuration object is created in main and handed to the application object. When the application object is initializing, it then calls the configurations interface functions and configures the project accordingly. The Configuration Object inherits from ConfigurationI. This provides future flexibility incase we need to create another Configuration Object, we wont have to change code in the application class.

#### Parser
TODO - Create Parser object