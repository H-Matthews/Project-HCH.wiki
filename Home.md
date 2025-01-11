# Purpose
This wiki should serve as a knowledge sharing mechanism for anyone looking for more intricate details about the design and implementation of our project.

You will see that we reinvent the wheel often instead of using well known and proven software solutions (Ex. Spdlog) this is because this project is primarily for educational purposes.

## Project Layout
The project is divided into libraries and a final executable build.

### Libraries
The libraries can be found under the libs directory in the Projects Root Directory. Currently, we have the following Libraries:

1. Core
    - Contains the most integral classes to our project such as Configuration, StateStack Architecture, Message Network, and the SceneGraph
2. Utility
    - Contains functions that are useful to developers such as Logging, and String manipulation

### Application
The Executable is built from the Applications directory. The source code in this directory are  specific to the game itself that we are building. For example, we will have specific game messages that will inherit from the Messages Class from the Core Library. It will be a more specific implmentation of this generic underlying class. Essentially the Game code will be an extension of the underlying classes in the Core Library

