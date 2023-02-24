### Valve Drivers

There are 9 valve drivers on the board. Valve zero is controlled by GPIO19 directly from the ESP32 chip. The other valves are accessed over I2C using the PCA9554 I2C expander. 

For the valves controlled over I2C, the following table shows how the bit number (0-7) map to a specific valve:

#### Table 1. I2C Bit to Valve mapping

|BIT| Valve Number|
|---| ------------|
| 0 | Valve 1|
| 1 | Valve 2|
| 2 | Valve 3|
| 3 | Valve 4|
| 4 | Valve 5|
| 5 | Valve 6|
| 6 | Valve 7|
| 7 | Valve 8|

