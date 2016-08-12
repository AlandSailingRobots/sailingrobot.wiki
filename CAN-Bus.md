# Overview
CAN Bus (Control Area Network Bus) is a vehicle bus using a message based protocol which allows multiple nodes to transmit and receive prioritized messages universally and asynchronously across the same bus.

In this project the CAN Bus is the communication link between the 5V box and the 12V box as well as the communication connection to the AIS, sail winch and wind vane encoder. In each box there is an Arduino Mega 2560 connected to the bus which may send and receive, forming the link between the two and connecting both ends to all other devices on the bus.

# Setting Up
## Setting Up an Arduino Mega for a CAN Bus
In order to connect an Arduino to a CAN Bus we use a [CAN Bus shield from Sparkfun](https://www.sparkfun.com/products/13262). The only pins necessary to establish the connection for both ends are listed below.

| CAN Bus Shield| Arduino Mega  |
| ------------- |:-------------:|
| GND           | GND           |
| +3.3V         | +3.3V         |
| RST           | RESET         |
| 2             | 2             |
| 10            | 53            |
| 11            | 51            |
| 12            | 50            |
| 13            | 52            |


# Links
- [Wikipedia](https://en.wikipedia.org/wiki/CAN_bus)
- [Seeed Studio CAN Bus Library](https://github.com/Seeed-Studio/CAN_BUS_Shield)