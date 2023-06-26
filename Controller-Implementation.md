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

# Control Algorithm
The core purpose of the `loop` function is to set the necessary motor voltage to stabilize the robot. The control algorithm is executed periodically based on the configured sample rate. This is achieved using the following implementation.

```cpp
static uint32_t control_cycle_start_us = micros();
if (millis() > control_cycle_start_us * 1e-3 + comm.rx_data.parameters.variable.General.h_ms) {
  control_cycle_start_us = micros();

  // Execute control algorithm
}
```

Here, the sample rate is can be interpreted as a minimum delay time between the previous and the next computation cycle. Other delays caused by long running code before or after this scope may cause the time between two control cycles to grow past the sample rate. Therefore, these secondary delays should be minimized to assure sufficient accuracy of the discretized control and state space model.

Initially, the sensor values are read and saved to the transmit data interface and the aliases `y1`, `y2` and `y3` referring to the components of the system output vector are created. The wheel speed cannot be measured directly thus calling `wheel_angle_rad.derivative()` simply refers to a digital sensor which infers the value using the backwards Euler approximation. This value is not used in the control algorithm but rather for debugging purposes.

```cpp
comm.tx_data.sensor.wheel.angle_rad = wheel_angle_rad();
comm.tx_data.sensor.wheel.angle_deriv_rad_s = wheel_angle_rad.derivative();
comm.tx_data.sensor.tilt.angle_rad = mpu.tilt_angle_from_acc_rad();
comm.tx_data.sensor.tilt.vel_rad_s = mpu.tilt_vel_rad_s();

double &y1 = comm.tx_data.sensor.tilt.vel_rad_s;
double &y2 = comm.tx_data.sensor.tilt.angle_rad;
double &y3 = comm.tx_data.sensor.wheel.angle_rad;
```

After the system measurements have been acquired, the correction step of the state observer is due. The corrected system states are stored using the variables `x1_corr`, `x2_corr`, `x3_corr` and `x4_corr` while the predicted system states are captured in `x1`, `x2`, `x3` and `x4`. The latter are initialized with 0. The corrected system states are understood as the final result for the state estimation and are later used for calculating the feedback control signal.

```cpp
correct_state_estimation(x1_corr, x2_corr, x3_corr, x4_corr, x1, x2, x3, x4, y1, y2, y3);
```

Moving forward, since feedforward model is used for following setpoint changes, the feedforward control signal `u_ff` has to be calculated next. The setpoint value `r` is expressed as a wheel angle setpoint in radians for further calculations.
The feedforward model states `x_m1`, `x_m2`, `x_m3` and `x_m4` are also zero-initialized.

```cpp
double r = -comm.rx_data.pos_setpoint_mm * WHEEL_MM_TO_RAD;  // Wheel angle setpoint in rad
calculate_feedforward_control_signal(u_ff, x_m1, x_m2, x_m3, x_m4, r);
```

Now, the feedback control signal `u` can be calculated using the balancing component `u_bal` which depends on the estimated states `x1_corr`, `x2_corr` and `x3_corr`, the positioning component `u_pos` which depends on the wheel angle `x4_corr` and the integral state `xi` as well as using the feedforward control signal `u_ff` computed earlier. It is worth noting that the tilt angle offset is incorporated by adjusting the feedforward model state `x_m2` according to the system coordinates. The motor voltage is set by calling `write_motor_voltage(double volt, double saturation, uint8_t decimals)`. The motor voltage is saturated by +/- 9 volts and the mapping to the 8 bit value required when using digital to analog conversion is executed using two decimal places.

```cpp
double x_m2_with_offset = x_m2 + comm.rx_data.parameters.variable.General.alpha_off;  // Account for the configured tilt angle offset
calculate_feedback_control_signal(u_bal, u_pos, x1_corr, x2_corr, x3_corr, x4_corr, xi, x_m1, x_m2_with_offset, x_m3, x_m4);
if (comm.rx_data.control_state) {
  u = u_bal + u_pos + u_ff;
}
int16_t motor_val = write_motor_voltage(u, 9, 2);
```

Finally, the prediction step of the state estimation and the feedforward model calculation is executed as a last step. Furthermore, the integral state is updated here as well.

```cpp
predict_state_estimation(x1, x2, x3, x4, u, y1, y2, y3);
predict_feedforward_model_state(x_m1, x_m2, x_m3, x_m4, u_ff);
predict_integral_action_state(xi, x4_corr, comm.rx_data.parameters.inferred.ff.Kc == (double)0 ? r : x_m4);  // If feedforward is defined (Kc != 0) use x_m4 as the setpoint instead

```

# Performance
The control algorithm's performance is evaluated by considering the minimum duration of a single program cycle. The minimum cycle time acts as a lower bound to the control sample time. The figure below shows a plot of the cycle time while the controller is operational thus stabilizing the MinSeg.

<div align="center">
  <img src="https://github.com/robin-mueller/minseg/assets/83639955/833df647-4ccd-45ce-939d-e69d02a0257e" width="40%">
</div>

It is observable that the typical minimum cycle time is averaging around 7 milliseconds. However, a big increase in cycle time to 55 milliseconds is visible at about 27 seconds. This spike is caused by interpreting received data that has been sent in order to change the algorithm's parameters. This operation takes significantly more time than executing the control algorithm itself. Fortunately, after having interpreted the data, the cycle time drops back to the lower default. Experiments have also shown that this disturbance doesn't cause the robot to fall over since this event occurs rather rarely so its negative effect for the controller's performance is minor. Running the control algorithm is thus possible with a maximum frequency around 100 Hz.
