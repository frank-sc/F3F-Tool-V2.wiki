## Sensor requirements (for F3F-Tool 2.x)
The F3F-Tool should work with all GPS-sensors with sufficient accuracy and data rate (10 Hz). It's strongly recommended to use sensors of the latest generation.<br>
Of course the sensor must support Jeti telemetry. Also it must and provide:
- lattitude
- longitude
- speed
- flight direction (new for F3F-Tool Version 2.x)

**_Important: If you are coming from F3F-Tool 1.x and reduced your telemetry-values as proposed it is strongly recommended to enable the 'flight direction' value for use with Version 2.x_**

## Tested sensors
I tested the tool with:
- GPS-Logger 3 (SM-Modellbau)
- HEPF GPS Sensor and Logger

both work fine, i prefer the SM GpsLogger 3 because it fits better in a Freestyler fuselage.

The original 'Jeti Duplex 2.4EX MGPS' should work fine also, but has quite large dimensions. An interesting alternative could be the 'Eagle' from 'rc electronics' with a data rate of 18 Hz, but needs also more room than the SM.
Both are not yet tested, as well as 'Power Box' or others.

## Sensor configuration
The following settings must be made in the sensor configuration (if configuration allows):
- Jeti Duplex Telemetry
- highest data rate (10 GHz)
- Distance / Speed mode: 2D
- if possible not needed telemetry values should be disabled

Sample for a 'SM GPS-Logger 3' configuration on PC via 'SM GPS-Konverter'

![GPS Logger Config](images/GpsLoggerConfig.jpg)

## Sensor installation in the model 
On instruction of the manufacturer the GPS-Antenna should point to the top (during the flight, not necessarily on the table, where some of the current models lie the other way around :). Also the antenna should not be covered by carbon, metal or cables. It will work and the sensor will find sufficient satellites, but the accuracy decreases significantly, we tested this.

![Antenna down](images/Ant_down.jpg)  ![Antenna covered](images/Ant_covered.jpg)

It may be a good idea to shorten the sensor's cable, cause it's getting pretty tight in a modern fuselage.
The sensor is simply connected to the receivers 'ext' slot, what might bring the challenge to care about power supply, if this was done before via 'ext' on a 6 channel RX (like i did). So you need a Y-cable, or power supply must be switched to another channel.

Here some pics of my installation in a Freestyler 5/6 fuselage. You might have to move the servos about 2 cm backward, or you can use a short battery (like 2 * 18500 cells)

![Sensor01](images/Sensor01.jpg)
![Sensor02](images/Sensor02.jpg)
![Sensor03](images/Sensor03.jpg)
![Sensor04](images/Sensor04.jpg)