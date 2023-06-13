This page illuminates the fundamental design idea that was incorporated into the controller implementation, the communication interface and when programming the GUI. It was aimed to create an easily modifiable and extendable workspace since different controller implementations and debug configurations were expected to be used during the project. This principle is referred to as dynamic development.

# Flexible Communication Interface
It was clear from the beginning that it is desirable to allow the system to change its behaviour during runtime without having to reprogram the Arduino when a bunch of parameters had to be changed. Moreover, a single controller implementation should handle parameters that are subject to change thus allowing for different system configurations to be achieved dynamically. To achieve this, parameters were needed to be included in the data that is received by the Arduino. Furthermore, this would require the communication interface to be changed as frequently as the controller implementation changes. Actually, the interfaces of both directions of communication have to be flexibly adjustable since also the information necessary to successfully comprehend the calculations, debug problems and monitor the real-time system is likely to change on every development iteration of the controller algorithm.

Therefore, a workflow was created that enabled the developer to define the communication interface in a text file according to the human readable JSON-format. The structure of the file looks like this:
```json
{
  "FROM_DEVICE": {
    "Name": "ValueType",
    "Nested": {}
  },
  "TO_DEVICE": {
    "Name": "ValueType",
    "Nested": {}
  }
}
```
The names `FROM_DEVICE` and `TO_DEVICE` have to be defined for compatibility. They separate the interface definition of the data sent respectively received by the Arduino. The data is structured using name-value pairs and can be nested arbitrarily. When defining a variable, one must specify its type. The variable type can be any primitive C++ type or a char array. The variable type is specified just as a variable would be declared in C++. For example `double`, `uint32_t` or `char[128]` works fine. The compatible types are limited by the considerations in the [C++ code generation algorithm](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/generate.ps1) and the [definition of the corresponding Python type](https://github.com/robin-mueller/minseg/blob/master/gui/application/communication/interface.py#L55-L69). 

## Access the Interface on the Arduino
The [C++ code generation algorithm](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/generate.ps1) generates the interface [header](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/interface.hpp) and [implementation](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/interface.cpp) to be used when programming the Arduino. This functionality simply allows for de-/serializing data from/to a [JsonDocument](https://arduinojson.org/v6/api/jsondocument/) object. Using this API, the programmer is able to rely on the native C++ struct mechanisms when handling data. Furthermore, this allows to detect assignment or naming errors during compile time, since the interface is translated to a statically evaluated struct. The [ArduinoJson](https://arduinojson.org) project offers functionalities for dynamically assigning or reading data, but it is not recommended to do so. Moreover, the described approach makes the embedded programming more robust regarding human error and easier to debug.

## Access the Interface in the GUI
The user interface is written in Python which is a dynamically interpreted programming language so verifying the interface during runtime is natively supported. Therefore, the interface can be accessed using dynamically evaluated objects of a class called [`DataInterface`](https://github.com/robin-mueller/minseg/blob/master/gui/application/communication/interface.py#L125). The program raises exceptions if incompatibilities are detected. These interface objects are dict-like objects and extend the functionalities of the built in python dictionary.

# Dynamic Visualization
The [plotting functionality](https://github.com/robin-mueller/minseg/wiki/User-Interface#plotting) is tightly connected to the definition of the interface. By default, all numerical data sent from the Arduino can be plotted by the program. The list of variables available for plotting is evaluated on application startup based on the current interface definition. The user doesn't have to change anything programmatically, which contributes to the dynamic nature of the development environment. The monitoring window of the user interface is a powerful tool for data visualization, above all because it is customizable during runtime.

# Integration of Matlab
For embedded programming it is desirable to only execute mathematical operations that are absolutely necessary and calculate suitable constants offline. A powerful engineering tool commonly used for designing control algorithms is [Matlab by MathWorks](https://se.mathworks.com/products/matlab.html). This project made use of this tool to design the state feedback controller and the feedforward model using the linear quadratic regulation (LQR) approach as well as to develop a Kalman filter for state estimation. The control design was validated by simulation, crucial design parameters were summarized and the communication interface was modified to allow for their transmission via Bluetooth. Hence, the parameters can be calculated offline thus reducing the computational load on the microcontroller but still be dynamically set since they're not statically defined in the source code of the Arduino program.

This approach of integrating Matlab in the development and testing process is user friendly and enables the developer to experiment quickly with different sets of design parameters. However, it heavily adds to the transmission capacity since state space control algorithms are expressed using matrices that grow large easily. The offline calculations are executed in [this](https://github.com/robin-mueller/minseg/blob/master/tools/control_design.mlx) Matlab Live Script and saved to a file which can be read by the GUI program.