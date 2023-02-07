# Introduction

First, the communication channel between vehicles must be set up to achieve multi-vehicle exploration using TARE.
For the communication channel, we have opted to use the MQTT protocol for fast and reliable data transmission.
Second, the communication channel must share important and relevant topics between vehicles to collaborate efficiently.

# **1. MQTT ROS Node Bridge**

The MQTT ROS Node Bridge package allows ROS topics and messages to be transferred between different ROS masters through MQTT which converts the ROS messages into MQTT messages and vice versa.
The MQTT ROS Node Bridge communicates through publishing topics onto the MQTT Broker which can then be subscribed to by devices connected to the same broker.

![Screenshot from 2023-02-07 01-44-22](https://user-images.githubusercontent.com/15362203/217045923-5f663f90-2c2e-49ff-8a28-a7169048b424.png)

This diagram illustrates the MQTT ROS Node Bridge communication channel.

After cloning the mqtt_bridge package, the `la_params.yaml` parameter file can be found under {TARE source path}/mqtt_bridge_config/la_params.yaml. 
The parameter file contains parameters such as the IP address of the MQTT brokers, port, ros topics to be bridged, and MQTT topics which the bridge subscribes and publishes to.

The IP addresses can be updated by changing the value of the `host:` key

![Screenshot from 2023-02-07 01-54-04](https://user-images.githubusercontent.com/15362203/217048158-b88dc053-ceb0-45f3-8644-5e403f938f88.png)

To add new IP addresses, do follow the format of the previous parameters:
*  `"number":` The "number" is to be renamed to the number continued from the previous broker number allocated in ascending order
*  `host:` the value of the host key is the IP address of the broker
*  `port:` the value of the port is the network port number
*  `priority:` the value of the priority set is in descending order in which the lowest number has the highest priority. This priority number determines the order in which the brokers are connected to.


The list of IP addresses of brokers can be scaled infinitely (not tested.

While the bridge parameter configuration is as follows:

![Screenshot from 2023-02-07 02-26-59](https://user-images.githubusercontent.com/15362203/217054748-b6243d21-75e8-4fd4-8755-5cc30eabb3b4.png)

| parameter | type |
| --- | --- |
| factory | message transformation type, either 'mqtt_bridge.bridge:RosToMqttBridge' or 'mqtt_bridge.bridge:MqttToRosBridge' |
| msg_type | ros message type |
| topic_from | Input topic name of either ROS or MQTT |
| topic_to | output topic name of either ROS or MQTT |

Please refer to this table for reference if any topic parameters are needed to be changed.

# Shared Topics
| ROS Topic name | MQTT Topic name | ROS Msg Type | Conversion | Description |
| --- | --- | --- | --- | --- | 
| `/state_estimation` | `ugv1` | nav_msgs: Odometry | Ros -> MQTT | publish odometry of 


