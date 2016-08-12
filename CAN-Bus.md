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

The shield uses a library found [here](https://github.com/Seeed-Studio/CAN_BUS_Shield) which has modifications specific to this project. The modified library is found in [our git repository](https://github.com/AlandSailingRobots/sailingrobot/tree/i2ctesting/AnalogArduino/ArduinoLibs/CAN_BUS_Shield-master).

## Connecting an Arduino Mega to a CAN Bus
The shield may be connected in two ways, via the DB9 connector and via the direct pins. The DB9 connection is more appropriate for connecting to a closed wire bus and for practical use. The direct pins are more appropriate for connecting to an open wire bus for debugging.

### Using the DB9 Connector
The DB9 connection requires a (TODO: male/female) cable. In order to use this connection, the three solder jumpers marked in the image below must be set to CAN. They are shipped with OBD11 as the default so this involves carefully cutting the connection between the centre pad and the left hand OBD11 pad before using a small amount of solder to bridge the centre pad with the right hand OBD11 pad. 

With this set up, the following pins correspond to the following signals on the shield DB9 pins.  

| Pin           | Signal        |
| ------------- |:-------------:|
| 7             | CAN_HI        |
| 2             | CAN_LO        |
| 3             | GND           |
| #             | 5V            |

# Links
- [Wikipedia](https://en.wikipedia.org/wiki/CAN_bus)
- [Seeed Studio CAN Bus Library](https://github.com/Seeed-Studio/CAN_BUS_Shield)