The process of exchanging information between the microcontroller and the user PC is required to be wireless. It is technically possible to connect to the Arduino via serial port, having the cable dangling around is however not beneficial for the robot stabilization performance. Bluetooth communication can nowadays be established easily since there are cheap electronic modules available. This project used for instance [this](https://www.olimex.com/Products/Components/RF/BLUETOOTH-SERIAL-HC-06/resources/hc06.pdf) HC-06 module to enable the Arduino to send information wirelessly. The only requirement for the user PC is to also be equipped with a Bluetooth module. This is a standard feature of modern notebooks.


# Setting up a Connection
The MinSeg comes with a Bluetooth module header which should be used to connect the module to the Arduino. [Here](https://www.instructables.com/Detect-and-ProgramConfigure-HC-06-Bluetooth-Module/) you can also find a comprehensive guide about how to use the module on an Arduino. Programmatically, there is literally no difference between serial and Bluetooth communication.

To establish a connection between the HC-06 and a Windows machine, one needs to search for the device in the Bluetooth settings and then start the pairing process. The user must enter a password to finish the pairing. By default, it is usually '1234' or '0000'. Once paired, the Windows machine can connect to the module which is indicated by a built in LED which stops blinking and lights up constantly instead.

# Important Considerations
The HC-06 module allows the Arduino to handle communication using the built in [Serial](https://reference.arduino.cc/reference/en/language/functions/communication/serial/) API since it connects to the microchip's serial pins with its transmit and receive pin. Just like with serial communication, one has to take the baud rate into consideration when transferring data.

## Determining a suited Baud Rate
The communication rate is limited by the following two factors:
* Serial Baud Rate
* Data Packet Size

The time it takes to send a single packet of data can be calculated by the following equation:

Packet Send Duration (s) = Packet Size (Bytes) * Actual Byte Duration (Bytes/s)

The actual byte duration is determined by the serial baud rate and considers also the start, end and parity bits of a serial message. It defines the time it takes to effectively send a single byte of data. A table with the most common baud rates and the corresponding actual byte durations can be found [here](https://lucidar.me/en/serialib/most-used-baud-rates-table/).

So based on the maximum packet size one can determine a suited baud rate. If the baud rate is low, data will be transmitted at a slower speed than with a higher baud rate, ultimately limiting the receive rate on the other side of the connection. This project utilizes an [asynchronous approach](https://github.com/robin-mueller/minseg/wiki/Controller-Implementation/#asynchronous-communication) to transmit and receive data via the Serial API. In this case, the publish frequency of data packets must be chosen consistently. That is, if the publish frequency is too high, the transmit buffer is subject to overflow. Additionally, the receive buffer will overflow if it is not read quickly enough due to long program cycle times, thus data will be lost.

## Changing the Baud Rate
The Bluetooth technology usually operates at a data rate of 1 to 3 Mbps (megabits per second). The HC-06 module takes care of handling the communication and provides a serial interface. The data rate of that interface, which is slower than the fundamental Bluetooth data rate, is configurable. [This sketch](https://github.com/robin-mueller/minseg/blob/master/tools/hc06_baudrate_cfg/hc06_baudrate_cfg.ino) provides the functionality to change the baud rate of the HC-06's serial interface. In this sketch you have to specify the baud rate currently used by the HC-06 module `CURRENT_BAUD_RATE` and the baud rate you want to change the serial interface to `baud_cfg` like in the example below.
```cpp
// hc06_baudrate_cfg.ino
const unsigned long long CURRENT_BAUD_RATE = 9600;
const HC06_BAUD_RATE_CFG baud_cfg = HC06_BAUD_RATE_CFG::B_115200;
```
When those two variables are defined accordingly, just upload the code to the Arduino (remember that it is necessary to remove the Bluetooth module from the MinSeg header first), put the HC-06 module back in place and press the reset button to restart the execution of the code. You can observe the status of the baud rate configuration sketch in the console if you leave the cable connected to the PC.

**Warning:** If you change the baud rate to higher than 115200, the Arduino won't be able to communicate with the HC-06 module anymore!

One might as well only test the communication with the HC-06 given the specified baud rate by setting the flag `ONLY_TEST_COMMUNICATION`. When doing so, running the HC-06 configuration sketch will ignore the variable `baud_cfg` and it is not tried to change the baud rate.

## Recovering the HC-06 module
The Arduino is not capable of communicating at higher baud rates than 115200 via serial port. If the HC-06 module's serial interface has been configured to a higher baud rate, resetting that setting requires a different approach. [This sketch](https://github.com/robin-mueller/minseg/blob/master/tools/hc06_baudrate_reset/hc06_baudrate_reset.ino) was created using [this](https://tools.krum.com.ar/save_your_hc-06) website. An according guide of how to recover the HC-06 module can be found [here](https://www.instructables.com/id/Recover-Misconfigured-HC-06-Bluetooth-Module). Using the in the article suggested approach sends the reset command using assembly language instead of the Serial API. However, that requires one to know at which baud rate the HC-06 is currently communicating. If that is unknown, one has to iterate and try every baud rate setting and test for a successful reset afterwards. 

# Communication Protocol
Once a connection between the HC-06 module and the user PC has been established, data can be exchanged with the Arduino. A good approach for testing the connection and becoming familiar with the respective APIs is to simply send characters and display them in the console on the other side of the connection. Moving forward, it becomes necessary to include a start token when sending data to allow for correct interpretation of the incoming message on the receiving side. This offers a possibility to synchronize the receiving process to the data stream. This approach is sufficient for periodic data transfers since the receiver can wait for the next start token and then issue the deserialization. However, the last message of a batch will not be deserialized until a new message arrives effectively desynchronizing the flow of information. When data is sent infrequently, this becomes a significant problem. To deal with this issue, one might introduce an additional end token to the data packet. This requires the receiver to constantly check if the received byte equals the end token. Another solution is to introduce a message header consisting of the start token and the message length in bytes. The receiver would thus increment a counter and compare it to the value that indicates the message length. This approach adds a level of error checking and the message metadata is inserted at the front of the packet. One might also combine these two approaches. 

However, in this project no end token was used. The resulting packet structure is depicted in the figure below. The start token can be any character, but it must not appear in the actual message. Therefore, the character `$` was used as a start token. The message length is encoded in [big endian format](https://en.wikipedia.org/wiki/Endianness) using 2 bytes. Ultimately, a data packet consists of $3 + n$ bytes.

<div align="center">
  <img src="https://github.com/robin-mueller/minseg/assets/83639955/19d9eedd-9674-4f65-bfc1-f3636934ec5b" width="50%">
</div>

## Message Format
The message containing the data can be of any format, but it is crucial that the receiver and sender agree on it. Since well developed and tested libraries regarding de-/serialization of JSON messages exist in both Python and Arduino, this format is chosen to be used. It is also readable by humans which simplifies debugging significantly. Furthermore, it is highly dynamic since it consists of name-value pairs, is arbitrarily nestable and offers great functionality for encoding primitive data types. These features make it well suited for serial communication and [dynamic development](https://github.com/robin-mueller/minseg/wiki/Dynamic-Development). On the contrary, the flexible nature of the JSON format comes at the cost of being rather inefficient when it comes to the message length. Although, using short names for values and nesting objects cleverly can make up for that to a certain extent.

## Limitations
Considering the given communication protocol structure, the maximum message length is $2^{16}$ bytes. However, it is unrealistic to send more bytes than that via serial communication since most systems don't support higher baud rates than 115200 bauds/s. At that rate the biggest packet possible of $2^{16} + 3 = 65539$ bytes would take approximately $5.7$ seconds to be received given big enough buffers.

Another general problem with communication is that the receiving instance cannot determine an error in transmission until the data packet hasn't been fully received yet. A simple way of solving this issue is to introduce a timeout for receiving packets. However, this functionality was not implemented during this project since serial communication turned out to be very robust and such errors were never noticed.
