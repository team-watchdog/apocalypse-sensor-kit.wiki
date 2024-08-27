## Installing the sensor module

**Select the Location**:
Choose a location near your crops to accurately measure the microclimate they are experiencing.

**Prepare the Ground**:
Dig a narrow hole approximately 1 foot deep.

**Install the Stand**:
- Insert the PVC standpipe into the hole and bury it about 1 foot deep.
- Refill the hole with soil, ensuring the standpipe is securely anchored.

**Install the Soil Moisture Sensor**:
- Insert the soil moisture sensor into the ground next to the PVC standpipe.
- Route the sensor wires into the pipe through a pre-drilled hole.
- Tie a knot in the wire inside the pipe to prevent the sensor from being pulled out.

**Install the Solar Panel**:
- Route the solar panel wires into the PVC pipe through the same or a separate hole.
- Tie a knot in the wires inside the pipe to secure the panel.
- It is important to make sure that the solar panel is not shaded. Even a partial shading of the solar panel can reduce its power generation by around 80%

**Attach the Enclosure**:
- Fit the body part of the enclosure onto the standpipe by inserting the pipe into the 2-inch side of the reduction socket.
- Route the soil moisture sensor wires and solar panel wires out through the body of the enclosure.

**Connect the Circuit**:
Take the plywood piece with the circuit and attach the solar panel wires and soil moisture sensor wires to their designated connections.

**Position the DHT11 Sensor**:
Insert the plywood piece into the body of the enclosure so that the Continuing the DHT11 sensor is positioned inside the standpipe at the drilled hole level.

**Attach the Light Intensity Sensor**:
Connect the light intensity sensor to the circuit.

**Verify Installation**:
Check the indicator LED. It should not be blinking, indicating that all sensors are properly connected and the system is ready to transmit data.

**Seal the Enclosure**:
If everything is functioning correctly, close the enclosure with the end cap.

## Installing the Receiver

**Choose the Installation Location**:
The receiver device should be placed under a shelter with access to a constant power supply, as it has higher power demands and needs to operate 24/7.

**Power the Receiver**:
Connect the micro USB power adapter to the micro USB port on the ESP32 Dev Kit V1.

**Check Connections**:
Ensure that the LoRa module and RTC are properly connected. If any peripherals are not connected correctly, the indicator LED will blink continuously, and the device will not start.

**Finalize Installation**:
Once all peripherals are connected and the indicator LED stops blinking, place the receiver device in a stable location where it can operate without interruptions.
