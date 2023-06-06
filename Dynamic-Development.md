This page illuminates the fundamental design idea that was incorporated into the controller implementation, the communication interface and when programming the GUI. It was aimed to create an easily modifiable and extendable workspace since different controller implementations and debug configurations were expected to be used during the project. This principle is referred to as dynamic development.

# Flexible Communication Interface
It was clear from the beginning that it is desirable to allow the system to change its behaviour during runtime without having to reprogram the Arduino when a bunch of parameters had to be changed. Moreover, a single controller implementation should handle parameters that are subject to change thus allowing for different system configurations to be achieved dynamically. To achieve this, parameters were needed to be included in the data that is received by the Arduino. Furthermore, this would require the communication interface to be changed as frequently as the controller implementation changes. Actually, the interfaces of both directions of communication have to be flexibly adjustable since also the information necessary to successfully comprehend the calculations, debug problems and monitor the real-time system is likely to change on every development iteration of the controller algorithm.

Therefore, a workflow was created that enabled the developer to define the communication interface in a text file according to the human readable JSON-format.
- Describe the structure of the file

## Access the Interface on the Arduino
- Explain the need to execute the cpp interface generation script

## Access the Interface in the GUI
- Explain the dynamic API generation

# Dynamic Visualization

# Integration of Matlab
