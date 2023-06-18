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

# Asynchronous Communication
Proceeding to the `loop` function of the program, information can be received and transmitted according to the following scheme
```cpp
// Evaluate the data that has been stored in the receive buffer
switch (comm.async_receive()) {
  // Handle return codes
  case Communication::ReceiveCode::NO_DATA_AVAILABLE:
    break;
  case Communication::ReceiveCode::PACKET_RECEIVED:
    break;
  case Communication::ReceiveCode::RX_IN_PROGRESS:
    break;
  case Communication::ReceiveCode::MESSAGE_EXCEEDS_RX_BUFFER_SIZE:
    break;
  case Communication::ReceiveCode::DESERIALIZATION_FAILED:
    break;
}

// Do something with the received data and populate the transmit struct.
comm.tx_data.foo = comm.rx_data.bar;

// Move data to the transmit buffer periodically
static uint32_t last_tx_update_ms = 0;
if (millis() > last_tx_update_ms + TX_INTERFACE_UPDATE_INTERVAL_MS) {
  last_tx_update_ms = millis();
  switch (comm.enqueue_for_transmit(comm.tx_data.to_doc())) {
    // Handle return codes
    case Communication::TransmitCode::TX_SUCCESS:
      break;
    case Communication::TransmitCode::TX_DOC_OVERFLOW:
      break;
    case Communication::TransmitCode::TX_BUFFER_TOO_SMALL_TO_FIT_DATA:
      break;
    case Communication::TransmitCode::TRANSMIT_RATE_TOO_LOW:
      break;
  }
}

// Deplete transmit buffer procedurally without blocking
comm.async_transmit();
```
The implemented communication API allows for an asynchronous receiving and transmission process which means that the program execution won't be blocked significantly when `comm.async_receive()` or `comm.async_transmit()` are called. This feature is key for achieving flexible communication while maintaining realtime capability. Furthermore, `comm.async_receive()` and `comm.enqueue_for_transmit(const JsonDocument &tx_doc)` support event handling thus return event codes that can be accounted for as in the switch cases above. The actual implementation of those events is omitted here but can be found in the source code.

In the following chapters it will be explained how the asynchronous communication is realized. Referring to the above scheme, the communication interface is exposed to the programmer in the form of the receive struct `comm.rx_data` and the transmit struct `comm.tx_data`. The receive struct can contain e.g. control parameters and is supposed to be read by the program. The transmit struct shall be assigned with debugging data or other necessary information concerning the current system state. As described [here](https://github.com/robin-mueller/minseg/wiki/Dynamic-Development#flexible-communication-interface) the definition of those objects is generated automatically referring to the communication interface file.

## Receiving Data
When information is being received via Bluetooth it is stored in the serial software buffer. This buffer can hold up to 64 bytes on the Arduino Mega by default. The data sent by the user interface would easily exceed it, so one might want to increase the size of the software buffer. However, this is not possible without modifying the Arduino source code. A secondary, larger buffer is introduced instead. Calling `comm.async_receive()` checks if a chunk of data has arrived and populates the secondary buffer iteratively until every byte of the incoming message has been moved. Incoming data is interpreted according to the [communication protocol](https://github.com/robin-mueller/minseg/wiki/Bluetooth-Communication#communication-protocol) defined for this project. 

The introduction of a secondary buffer is adding unnecessary complexity but allows the project to still be able to work on other systems without needing to recompile the Arduino source code manually. Furthermore, it has to be noted that the built in buffer is still subject to overflow if the data cannot be moved quickly enough to the secondary buffer. The speed at which data is received depends on the baud rate of the serial communication as described [here](https://github.com/robin-mueller/minseg/wiki/Bluetooth-Communication#determining-a-suited-baud-rate). To ensure reading the data quicker than it is received, a periodic interrupt routine is implemented that executes [this](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/comm.cpp#L46-L58) function at the necessary frequency. The interrupt routine is enabled by setting a flag called `ENABLE_RX_INTERRUPT_POLLING` [here](https://github.com/robin-mueller/minseg/blob/master/controller/src/communication/comm.hpp#L8). If this flag is not set, the mentioned function will be executed when calling `comm.async_receive()` which might not be sufficiently frequently since the evaluation of the control algorithm is able to greatly delay the execution of the program. Testing has shown, that the introduction of this interrupt routine is not harming the control performance significantly. Further details regarding the performance of the implementation are discussed under [Performance](#Performance).

## Transmitting Data
To transmit data it is necessary to create a data packet containing the information and move this packet to the transmit buffer. Again, a secondary buffer is used since the built in buffer would be too small to fit the typical message size. This task is completed by calling `comm.enqueue_for_transmit(const JsonDocument &tx_doc)`. This function takes a [JsonDocument](https://arduinojson.org/v6/api/jsondocument/) object that contains the relevant data. The transmit interface object `tx_data` implements a convenience function `comm.tx_data.to_doc()` for this purpose. Once the transmit buffer is populated with data, `comm.async_transmit()` should be called to move the data from the independent software buffer to the built in buffer. A concurrent process on the Arduino sends the information stored in that buffer byte by byte via the serial interface. Because of the limited size of the built in buffer, the data in the secondary transmit buffer cannot be published entirely in a single iteration. Instead, `comm.async_transmit()` only populates the space available in the built in buffer and then returns. So it is recommended to call this function as frequently as possible. The programmer is able to keep track of the transmission progress by checking its return value which is the number of bytes that have not yet been transmitted.

# Control code

# Performance
 