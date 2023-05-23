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

So based on the maximum packet size one can determine a suited baud rate. If the baud rate is low, data will be transmitted at a slower speed than with a higher baud rate, ultimately limiting the receive rate on the other side of the connection. -- Hint to problems with asynchronous communication

## Changing the Baud Rate

## Recovering the HC-06 module

# Communication Protocol
