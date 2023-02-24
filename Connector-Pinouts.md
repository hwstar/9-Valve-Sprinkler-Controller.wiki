### Power Connector

The 2 pin power connector J402 accepts 22-28VAC power at 60Hz from a 40VA wall transformer with an internal fuse (IMPORTANT!). A suitable transformer can be found [here](https://www.amazon.com/Transformer-Auto-resetting-Compatible-Doorbell%EF%BC%8CNest-Thermostat/dp/B085WPNC29)


### Valve Connector

J401 is the valve connector. It has the following pinout:

### Table 1. Valve Connector

|PIN| Signal|
|----| ----------------|
| 1  | Valve 0|
| 2  | Valve 1|
| 3  | Valve 2|
| 4  | Valve 3|
| 5  | Valve 4|
| 6  | Valve 5|
| 7  | Valve 6|
| 8  | Valve 7|
| 9  | Valve 8|
| 10 | Valve Return|
| 11 | Valve Return|
| 12 | Valve Return|

Valve wires are connected to one of terminals 1-9 and one of the valve return terminals 10-12


Note: The valves used must not draw more than 0.4 amps each. Do not put more then 1 valve on a valve driver.


### Serial Connector


The Serial connector J301 is pinned out to accept an FTDI cable. It is a 1x6 2.54mm pitch header located to the right of the ESP32 board. The serial connector is used to upload firmware to the Sprinkler controller should the OTA programming fail.  The pinout of this connector is:


#### Table 2. FTDI Connector

|PIN| Signal|
|---|------------------------- |
| 1 | Ground |
| 2 | No connection |
| 3 | No Connection |
| 4 | RXD referenced to ESP32 |
| 5 | TXD referenced to ESP32 |
| 6 | No Connection |

### Expansion Connector

The expansion connector J201 is an 8 pin 3mm pitch Molex micro fit connector (43025 series). It will allow for future expansion of the sprinkler controller to add additional zones.

#### Table 3. Expansion Connector

|PIN| Signal|
|---|-----------------------------|
| 1 | 24VAC live |
| 2 | DC Ground |
| 3 | I2C SCL |
| 4 | DC Ground |
| 5 | 24VAC Return |
| 6 | 3.3V
| 7 | I2C SDA |
| 8 | DC Ground |
