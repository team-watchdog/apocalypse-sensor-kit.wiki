## Sensor module software

### Development tool

All firmware developments used in this project is done on the [Arduino IDE](https://www.arduino.cc/en/software).

The Arduino IDE (Integrated Development Environment) is a user-friendly software platform used for writing, compiling, and uploading code to Arduino microcontroller boards. It supports C and C++ programming languages and includes a vast library of pre-written code and functions, making it accessible for beginners and powerful enough for advanced users. The IDE provides a simple interface for code development, debugging, and serial communication with the board. It's widely used in educational, hobbyist, and professional projects, enabling quick prototyping and development of electronics and embedded systems.

To program the Arduino Pro Mini and ESP32 Dev Kit V1, the following board packages need to be installed via the **Board Manager** in the Arduino IDE:

- Arduino AVR Boards by Arduino

  ![Arduino AVR Boards](https://github.com/user-attachments/assets/72a650ff-9e4a-4319-8dba-f8a0cd7b68c5)

- [Esp32](https://github.com/espressif/arduino-esp32) by Espressif Systems

  ![ESP32 Board Package](https://github.com/user-attachments/assets/e71b7032-8209-420f-bcea-22b747010e4c)

### Software Dependencies

This project requires the following libraries:

- [DHT sensor library for Arduino](https://www.arduino.cc/reference/en/libraries/dht-sensor-library/) by Adafruit

  ![DHT library](https://github.com/user-attachments/assets/f4c748a9-18f1-4ac7-8953-6b88a0721740)

- [Adafruit Unified Sensor](https://www.arduino.cc/reference/en/libraries/adafruit-unified-sensor/) by Adafruit

  ![Adafruit Unified Sensor Library](https://github.com/user-attachments/assets/6c47cd58-db15-4654-a960-b1ccdc9d6f34)

- [BH1750](https://www.arduino.cc/reference/en/libraries/bh1750/) by Christopher Laws

  ![BH1750 Library](https://github.com/user-attachments/assets/bee2e3e2-730e-4281-82bf-9bf57cb6390a)

- [LowPower](https://github.com/rocketscream/Low-Power) by Rocket Scream Electronics

  ![LowPower Library](https://github.com/user-attachments/assets/073ea52e-8d17-406f-8899-8edd6e6db4f1)

- [LoRa](https://www.arduino.cc/reference/en/libraries/lora/) by Sandeep Mistry

  ![LoRa Library](https://github.com/user-attachments/assets/ffa74a12-c58a-4806-b9b9-3e26391fa8a6)


Ensure these are installed in your Arduino IDE before compiling the code.

### Pin Configuration

- DHT11 sensor: Pin 8
- Soil moisture sensor data: Pin A0
- Soil moisture sensor power: Pin 7
- Battery voltage measurement: Pin A1
- BH1750 sensor: I2C pins
- LoRa module: SPI pins

### Functionality

1. The device initializes all sensors and the LoRa module.
2. It generates or retrieves a unique ID for the node.
3. BH1750 sensor is initiated in `ONE_TIME_HIGH_RES_MODE` for it to work in the lowest power consumption setting.
4. Soil moisture sensor is disconnected from power via a transistor to prevent unnecessary power draw.
5. It then enters a loop of:
   - Waking up and reinitializing LoRa
   - Reading sensor data
   - Transmitting data via LoRa
   - Entering a low-power sleep mode

### Message Format

The LoRa message is formatted as follows:
```
##NETWORK_ID@ENVSENSOR@NODE_ID:SEQUENCE:TIMESTAMP@TEMP;HUMIDITY;LIGHT;SOIL@BATTERY@CHECKSUM$$
```

- `##`: Start delimiter
- `NETWORK_ID`: Identifier for the network (e.g., "WD")
- `ENVSENSOR`: Message type identifier
- `NODE_ID`: Unique identifier for this sensor node
- `SEQUENCE`: Message sequence number
- `TIMESTAMP`: Current timestamp (milliseconds since boot)
- `TEMP`: Temperature reading (°C)
- `HUMIDITY`: Humidity reading (%)
- `LIGHT`: Light intensity (lux)
- `SOIL`: Soil moisture reading (V)
- `BATTERY`: Battery voltage (V)
- `CHECKSUM`: Hexadecimal checksum of the message
- `$$`: End delimiter

Example:
```
##WD@ENVSENSOR@0002:10:5000@24.50;53.20;216.33;0.89@3.70@a08$$
```

To parse this message:

1. Split the message by `@` characters
2. Further split the third part (after ENVSENSOR) by `:` to get node info
3. Split the fourth part by `;` to get environmental sensor readings
4. The fifth part contains the battery voltage
5. Everything between `##` and `$$` should be used to verify the checksum

## Soil moisture sensor calibration

**Identify Calibration Points:**

- `dryValue`: This represents the analog value output by the sensor when the soil is completely dry. The default dry value is set to 690.
- `wetValue`: This represents the analog value output when the soil is completely saturated with water. The default wet value is set to 380.

**Collect Calibration Data:**

- Place the soil moisture sensor in a sample of completely dry soil (or leave it exposed to air) and record the analog value. This is the dry value.
- Submerge the sensor in a sample of water-saturated soil and record the analog value. This is the wet value.

**Adjusting Calibration Values:**

The default calibration values (`dryValue = 690` and `wetValue = 380`) may need to be adjusted depending on,
- Sensor Variability: Different sensors might have slight variations in their readings.
- Environmental Conditions: Soil type, salinity, and temperature can affect the sensor's readings.

### IMPORTANT: Network ID Configuration

The Network ID is a crucial parameter that MUST be customized for your specific implementation. It serves as a filter for the receiver device to process only messages from sensors within its group.

- You MUST change the `NETWORK_ID` in the code to a unique, short identifier for your sensor network.
- Keep the Network ID as short as possible (e.g., "A1", "B2") to minimize transmission length.
- Ensure all sensors in your network and the corresponding receiver use the same `Network_ID`.

Failure to change the `Network_ID` may result in:

1. Interference with other sensor networks
2. Inability to properly filter and process your sensor data

![Network ID Configuration](https://github.com/user-attachments/assets/1794fb03-952c-4631-9f23-4ffa94f5e1d0)

### Setup and Installation

1. Connect all sensors and the LoRa module to the Arduino board according to the pin configuration.
2. Install all required libraries in the Arduino IDE.
3. Copy the provided code into the Arduino IDE.
4. Adjust any necessary parameters (e.g., `NETWORK_ID`,`LORA_FREQUENCY`).
5. Upload the code to the Arduino board.

### Unique ID Generation

The device generates a unique 5-digit ID for each node, which is stored in EEPROM:

- On the first run, it generates a random ID based on sensor readings and analog noise.
- The ID is stored in EEPROM and reused on subsequent boots.
- This ensures each node has a persistent, unique identifier.

### Power Management

The device uses low-power sleep modes to conserve energy. It sleeps for approximately 15 minutes between readings (adjustable via `SLEEP_CYCLES`).

### Setup and Installation

1. Build the circuit according to the given schematic.
2. Install all required libraries in the Arduino IDE.
3. Download and open the provided code on the Arduino IDE.
4. Adjust any necessary parameters (e.g., `NETWORK_ID`, `LORA_FREQUENCY`).
5. Connect the TTL converter to the Arduino Pro Mini.
6. Upload the code to the Arduino Pro Mini.

### Troubleshooting

- Compilation errors might be caused by not installing the correct libraries.
- If sensors fail to initialize, the built-in LED will blink rapidly.
- Enable `DEBUG` mode for verbose serial output to diagnose issues.
- Ensure all connections are secure and the power supply is adequate.
- Verify that the LoRa frequency matches your regional regulations.

### **Steps to Upload Firmware:**

1. **Connect the TTL Converter to the Arduino Pro Mini:**
   - **GND** on the TTL converter to **GND** on the Pro Mini.
   - **VCC** on the TTL converter to **VCC** (3.3V) on the Pro Mini.
   - **TX** on the TTL converter to **RX** on the Pro Mini.
   - **RX** on the TTL converter to **TX** on the Pro Mini.
   - **DTR** (if available) on the TTL converter to the **DTR** pin on the Pro Mini for auto-reset during upload.

2. **Set Up the Arduino IDE:**
   - Open the Arduino IDE.
   - Go to **Tools > Board** and select **Arduino Pro or Pro Mini**.
   - Go to **Tools > Processor** and select **ATmega328P (3.3V, 8 MHz)**.
   - Go to **Tools > Port** and select the COM port corresponding to your TTL converter.

3. **Upload the Sketch:**
   - Open the sensor module firmware Arduino sketch.
   - Click on the **Upload** button in the IDE.
   - The firmware will be uploaded to the Arduino Pro Mini. If the DTR is connected, the upload should start automatically.

4. **Troubleshooting:**
   - If the upload fails, check the connections and ensure the correct COM port and board settings are selected.

## Receiver Device Software

### Software dependencies

- SPI library - inbuilt library
- FS library - inbuilt library
- [RTCLib library](https://www.arduino.cc/reference/en/libraries/rtclib/) by Adafruit

  ![RTCLib Library](https://github.com/user-attachments/assets/689850a7-30d1-445a-8659-884c6beb728b)

- [LoRa library](https://www.arduino.cc/reference/en/libraries/lora/) by Sandeep Mistry

  ![LoRa Library](https://github.com/user-attachments/assets/ffa74a12-c58a-4806-b9b9-3e26391fa8a6)

- SPIFFS library - inbuilt library
- BLE Libraries (BLEDevice.h, BLEServer.h, BLEUtils.h, BLE2902.h) - inbuilt library

### Pin Configuration

- LoRa module: SPI pins (ss - 5, rst - 14, dio0 - 4)
- RTC module: I2C pins

### Functionality

The receiver device software is responsible for initializing the hardware components, handling incoming data, and providing a command-line interface (CLI) for interaction.

1. **Initialization:**
   The device initializes the RTC, BLE and LoRa module.

2. **BLE Initialization:**
   - A BLE service is created.
   - Under this service:
     - A read-only characteristic is created for reading the latest file name in the /data folder.
     - A read/write characteristic is created to allow a connected BLE device to write the file name it wants to read and read that file line by line.

3. **Task Management:**
   FreeRTOS tasks are created for BLE services and LoRa services to run concurrently without task congestion.

4. **Command Line Interface (CLI):**
   The CLI provides the following functionalities:
   - List all files and directories in the current directory
   - Read specific files (data files and log files)
   - Delete specific files
   - List all files in a specific directory
   - Show total and used capacity of SPI flash
   - Show used capacity in bytes and as a percentage
   - Set the RTC time
   - Set the RTC date
   - Display the current date and time
   - Show the command catalog

### Data Handling

1. **Receiving and Processing Data (LoRa Services):**
   - Upon receiving a packet, the message is read character by character and stored in the receivedMessage string.
   - Specific parts of the message, such as the network ID and checksum, are extracted and validated.

2. **Message Validation**:
   - The code looks for specific delimiters (`##` and `@`) to locate the network ID.
   - If the network ID matches the expected `NETWORK_ID`, the message is processed; otherwise, it is discarded.

3. **Checksum Validation**:
   - If the network ID matches, the code extracts the message portion for checksum calculation.
   - The calculated checksum is compared with the checksum in the received message. If they match, the message is valid; otherwise, it is discarded.

4. **Parsing the Message (parseLoRaMessage)**:
   - The function extracts various data fields:
     - Network ID
     - Node ID
     - Sequence Number
     - Timestamp (wake time of the sensor module)
     - Sensor Readings (temperature, humidity, light, soil moisture)
     - Battery Voltage
     - Checksum

5. **Data Storage**:
   - Valid messages are processed and stored in SPIFFS (SPI Flash File System) storage.
   - Data is stored in the format: ```nodeID,batteryVoltage,temperature,humidity,light,soilMoisture,unixtime```(received time).
   - The file path is determined by the UNIX timestamp of the start of the current day.

6. **Logging**:
   - Events such as message saving, checksum mismatch, or unmatched network ID are logged.
   - Logs include details like ```Node ID, Sequence Number, wake time, RSSI```.

7. **Checksum Calculation (calculateChecksum)**:
   - The function computes a checksum by summing the ASCII values of all characters in the message.
   - This ensures the integrity of the received message.

### Cyclic Recording
To ensure that the flash chip doesn't run out of space, a cyclic recording feature is used.

This feature will automatically check the storage usage and automatically delete the oldest files if the usage goes above 75%

### Important: Network ID Configuration

Ensure the Network ID on the receiver device matches the Network ID on the sensor module.

Incorrect Network ID configuration can result in:

1. Interference with other sensor networks.
2. Inability to properly filter and process your sensor data.

![Network id config](https://github.com/user-attachments/assets/ea9fbce8-4fb4-44a9-9130-286791859b2c)

### **Steps to Upload Firmware:**

1. **Connect the ESP32 Devkit V1 to Your Computer:**
   - Use a micro USB cable to connect the ESP32 Devkit V1 to your computer. Ensure the cable is a data cable, not just a charging cable.

2. **Select the Board and Port:**
   - Go to **Tools > Board** and select **ESP32 Dev Module**.
   - Go to **Tools > Port** and select the COM port corresponding to your ESP32.

3. **Upload Your Sketch:**
   - Open the Receiver Device Arduino sketch on the Arduino IDE.
   - Click the **Upload** button (right arrow icon).
   - The IDE will compile the sketch, and you should see "Connecting..." in the output window.

4. **Press the BOOT Button (if needed):**
   - If the upload process does not start automatically, press and hold the **BOOT** button on the ESP32 until you see the upload progress bar start moving, then release the button.

5. **Verify the Upload:**
   - Once the upload is complete, you should see the message **"Done uploading."** in the IDE.

6. **Troubleshooting:**
   - If the upload fails, double-check your COM port, ensure the correct board is selected, and try holding the **BOOT** button during the upload process.
   - Make sure the ESP32 drivers are correctly installed on your computer. 

### Setup and Installation

1. Connect the RTC and LoRa module to the esp32 dev kit v1.
2. Install all required libraries in the Arduino IDE.
3. Download and open the provided code on the Arduino IDE.
4. Adjust any necessary parameters (e.g., NETWORK_ID, LORA_FREQUENCY).
5. Upload the code to the esp32 devkit v1.
6. Check the RTC time by typing `DATETIME` on the serial monitor
7. If the date and time is off, adjust it using the `SETDATE <YYYY-MM-DD>` and `SETTIME <HH:MM:SS>` commands

### Troubleshooting

- Compilation errors might be caused by not installing the correct libraries.
- If peripherals fail to initialize, the built-in LED will blink rapidly.
- Enable `LOGGING` mode for system to record logs.
- Ensure all connections are secure and the power supply is adequate.
- Verify that the LoRa frequency matches your regional regulations.

## Mobile Application

The mobile app is built using flutter and it's designed for managing and monitoring garden sensors through Bluetooth connectivity. It allows users to connect to receiver devices, scan for and add sensor nodes, view sensor data, and analyze sensor readings over time.

### Key Components

#### 1. Landing Page

- Welcomes users to the Garden app
- Provides a button to connect a receiver device

<img src="https://github.com/user-attachments/assets/0b7c7077-4561-4429-a4b4-fac664d34dd8" alt="Landing Page" width="25%">

#### 2. Receivers Management

- Displays a list of connected receiver devices
- Allows users to edit receiver names
- Implements a refresh mechanism to update the list

<p>
<img src="https://github.com/user-attachments/assets/e59cca6f-ad35-46ed-b4cd-4b91b43ab913" alt="Receivers Management" width="25%">
<img src="https://github.com/user-attachments/assets/7efd0734-ff45-4e81-867c-738c1c9fbc12" alt="Edit Receiver Name" width="25%">
</p>

#### 3. Device Scanning

- Scans for available Bluetooth devices
- Filters devices based on a specific service UUID
- Allows users to add new devices to the system

<img src="https://github.com/user-attachments/assets/d0ea0251-90b9-4f15-a748-2604ac2af484" alt="Device Scanning" width="25%">

#### 4. Sensors Overview

- Shows a list of connected sensor nodes
- Implements a dropdown to select the current receiver
- Displays a sync card (used to sync data from a receiver device)

<img src="https://github.com/user-attachments/assets/0b343c0c-4954-48e3-9473-7126248ddb4f" alt="Sensors Overview" width="25%">

#### 5. Sensor Detail View

- Provides detailed information about a specific sensor node
- Displays graphs of sensor data over time
- Allows users to edit sensor name and description
- Implements time range selection for data viewing (24h, 7d, 30d, custom)

<p>
<img src="https://github.com/user-attachments/assets/c00392ac-648e-4994-9055-498126fe2f8a" alt="Sensor Detail View" width="25%">
<img src="https://github.com/user-attachments/assets/5df68d67-a216-4c4f-bc11-6759b3991d5f" alt="Date selection" width="25%">
</p>

### Key Features

1. Bluetooth device scanning and connection
2. CRUD operations for receivers and sensor nodes
3. Data visualization through graphs
4. Time-based data filtering
5. Editable device information

### Data Management

- Uses DAO (Data Access Object) pattern for data operations
- Implements separate DAOs for receivers, nodes, and sensor data
- Utilizes SQLite database (implied by DAO structure)

### UI Components

- Custom widgets like `SensorCard`, `GraphCard`, and `SyncCard`.
- Implements a side menu for navigation.
- Uses Material Design components and custom styling.

### Bluetooth Low Energy Integration

- Utilizes the `flutter_blue_plus` package for BLE operations.
- Implements scanning, connecting, and service discovery for BLE devices.

### Data Visualization

- Uses custom `GraphData` and `GraphInterval` models for data representation.
- Implements dynamic graph generation based on selected time ranges.