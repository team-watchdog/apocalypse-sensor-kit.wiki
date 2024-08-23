# System Architecture

## Overview of the sensor network

The sensor network is based on a three-component architecture:

1. **Sensor Module**: Deployed outdoors, this module is designed to operate under various environmental conditions, collecting data throughout the day. It is optimized for low power consumption and periodically transmits environmental data via long-range radio communication.

2. **Central Receiver Module**: Positioned in a sheltered location within the field, this device is more powerful than the sensor modules. Its primary function is to receive data from multiple sensor modules, validate the source, and check the integrity of the data. Messages from unauthorized devices or those containing corrupted data are discarded. Valid data is parsed and securely stored for further processing.

3. **Mobile Application**: This app enables users to connect to the receiver module, import the stored data, and visualize it. The mobile interface allows for an intuitive representation of the environmental data collected by the sensor network.

## Components used

This project utilizes various components for data collection, communication, and system architecture:

- **Environmental Sensors**: The system employs temperature and humidity sensors, light intensity sensors, and soil moisture sensors to gather comprehensive environmental data from the field.

- **Communication Hardware**: Long-Range (LoRa) radio modules are used to facilitate communication between the sensor modules in the field and the central receiver module. This technology enables robust and reliable data transmission over long distances.

- **Mobile Application Connectivity**: Bluetooth Low Energy (BLE) is employed for communication between the mobile application and the receiver module, allowing users to easily access and visualize the collected data.

- **Network Architecture**: The system implements a many-to-one transmitter-receiver architecture. This design allows the central receiver module to manage an effectively unlimited number of sensor modules. The architecture supports the seamless addition or removal of sensor nodes without requiring any reconfiguration on the receiver's part.

- **Range Capabilities**: The use of LoRa technology enables sensor modules to be placed up to 1 km away from the receiver device, ensuring flexibility in the deployment of the sensor network.