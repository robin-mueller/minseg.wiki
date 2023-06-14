In this chapter, the most important aspects of the Arduino program code shall be illuminated. The Arduino is responsible for communicating with the internal measurement unit, the DC motor and the HC-06 Bluetooth module. Furthermore, the microcontroller performs time critical, periodic calculations which realize the control algorithm in discrete form. The following explanations refer to the [program root file](https://github.com/robin-mueller/minseg/blob/master/controller/controller.ino) that defines the `setup` and `loop` functions compulsory within the Arduino architecture.

# Program Initialization
When booting the program on the Arduino, the system is set up for operation. With
```cpp
Serial.begin(115200);
while (!Serial) {};
comm.setup();
```
the communication is initialized. The Serial API is used for the [Bluetooth communication](https://github.com/robin-mueller/minseg/wiki/Bluetooth-Communication).

Then, the wheel encoder and the IMU are configured by executing
```cpp
mpu.setup();
wheel_angle_rad.setup();
```
For the aspects discussed in the following it is not necessary to understand what the setup methods do in detail. Just keep in mind that it is those methods that configure the system environment and execute commands that are only supposed to run once.

# Control code
# Asynchronous Communication 