Thermostat is 2-channel temperature controller EEM based on the Thorlabs [MTD415T](https://www.thorlabs.com/thorproduct.cfm?partnumber=MTD415T), capable of driving 6W into a TEC or resistive heater. Discussion of this EEM is [here](https://github.com/m-labs/sinara/issues/461). 

# Overview
- **Channel count**: 2
- **Sensor**: 10k NTC thermistor
- **Load (heater/TEC) drive**: up to 6W (+-1.5A with 4V compliance, 2.66 Ohm load for optimal performance)
- **Form factor:** 3U module or stand-alone AL enclosure (Hammond [1455C1202](https://www.hammfg.com/part/1455C1202)). 3U form factor enables 2 modules stacking and sharing Ethernet-UART converter and PoE converter
- **Output connectors**: Sensor and load connect via either terminal block connector on the front panel or via internal 100mil pin-header.
- **Programming interface**: UART (1 per channel) accessible via RJ45 connector on the front panel 
- **Power supply**: +12V DC (1.5A max) supplied either by a front-panel barrel connector, via 100mils Zotino connector or PoE (up to 30W).
- **Ethernet to UART converter:** TM4C or Wiznet module (default)

# Comments
- Idea is to keep this board as simple as possible, simply consists of: the thorlabs IC; PoE module, a 5V SMPS; Ethernet to serial converter and the connectors. 
- 1 LED per channel to indicate if the temperature is in range (connects to the STATUS pin of the Thorlabs IC). Also, have a single power LED.
- 0R resistors on the thorlabs IC enable pins to allow them to be disabled for debugging purposes.
- Add header/tespoints for standard UART to USB interface (useful for testing). Should be 4-pin with GND, 5V, Tx, Rx
- add unique ID chip for TM4C and identification purposes.


### 2 channel 3U version
![2 channel 3U version](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%203U_2.PNG)

### 4 channel 3U version with shared Ethernet controller
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%203U_4.PNG)

### 2 channel stand-alone version
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_1.PNG)
![](https://github.com/sinara-hw/Thermostat/blob/master/DOC/Thermostat%20standalone_2.PNG)
