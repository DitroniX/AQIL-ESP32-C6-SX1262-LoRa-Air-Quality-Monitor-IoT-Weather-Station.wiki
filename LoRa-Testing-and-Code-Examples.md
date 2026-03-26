A number of example LoRa Arduino code samples are provided in repository for the **AQIL**.

Typically these are basic examples of getting the LoRa E22-900MM22S talking to the ESP32-C6.

Fast SPI communications is used, rather than slower UART control.


## LoRa Enable:

Remember to put the LoRa Enable jumper on, or no LoRa code will work.   

This jumper adds 3V3 supply to the E22-900MM22S.

## Important:

More importantly, you MUST ENSURE AN ANTENNA, OR RF LOAD, IS CONNECTED TO THE LORA MODULE - BEFORE TX

**Failure to do so, may damage the LoRa Transmitter PA and invalidate all warranty.**

## Point to Point Test

An example application is provided called 'LoRa_Point_to_Point_Test'.  This can be used to send and/or receive an example message between, two or more AQIL / LoRa devices.

Simply flash the same code to two, or more devices, and by pressing the USER button, the device will then broadcast a LoRa message.

* BLUE Led = TX Message
* GREEN Led = RX Received

### Example Serial Monitor Output

    [SX1262] Initializing ... success!
    
    Ready!
    
    AQIL MAC Address:	9C:13:9E:D0:1F:18
    
    AQIL - LoRa Air Quality Monitor IoT Weather Station
    
    AQIL - LoRa Point-to-Point Messaging
    
    Press USER Button to send Message
    
    Received:  RSSI: -38.00 dBm   SNR: 10.75 dB	RX: Hello from ESPKnack 408278CC  #2
    
    Received:  RSSI: -37.00 dBm   SNR: 11.50 dB	RX: Hello from ESPKnack 408278CC  #3
    
    Button Pressed	Sending: 			TX: Hello from AQIL 4087F30C  #0
    
    Button Pressed	Sending: 			TX: Hello from AQIL 4087F30C  #1
    
    Received:  RSSI: -61.00 dBm   SNR: 6.25 dB	RX: Hello from ESPRanger #0C  #1
    
    Received:  RSSI: -57.00 dBm   SNR: 9.00 dB	RX: Hello from ESPRanger #1C  #1
    
    Received:  RSSI: -37.00 dBm   SNR: 11.25 dB	RX: Hello from ESPKnack 408278CC  #4
    
    Button Pressed	Sending: 			TX: Hello from AQIL 4087F30C  #2
    
    Button Pressed	Sending: 			TX: Hello from AQIL 4087F30C  #3
    
    Received:  RSSI: -37.00 dBm   SNR: 11.25 dB	RX: Hello from ESPKnack 408278CC  #5
    
    Received:  RSSI: -38.00 dBm   SNR: 10.50 dB	RX: Hello from ESPKnack 408278CC  #6
      
