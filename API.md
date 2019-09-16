# MQTT Utilities plugin API description


**MQTT Client Interface**
* [Creating MQTT Client](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#mqtt-client)
* [Connect](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#connect)
* [Disconnect](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#disconnect)
* [Subscribe](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#subscribe)
* [Unsubscribe](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#unsubscribe)
* [Publish](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#publish)
* [Event handlers](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#event-handlers)

**MQTT Data Structures**
* [Client configuration](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#client-configuration)
* [Connection data](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#connection-data)
* [Message](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#message)

## MQTT Client Interface

MQTT Client Interface represents the object that handles all communication with MQTT broker. It provides a set of methods that allow performing basic operations defined in MQTT protocol.

### Creating MQTT Client

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/CreateInterface_Scr.PNG" width="200">

To create MQTT client call `CreateMqttClient` function. It takes [MqttClientConfig](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#client-configuration) structure as a parameter which specifies client settings like host URL, port number, client ID.

### Connect

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Connect_Scr.PNG" width="200">

To establish connection with MQTT broker call `Connect` function on MQTT Client. Client connects to broker which was specified by [MqttClientConfig](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#client-configuration) structure during its creation. The function takes [MqttConnectionData](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#connection-data) structure as a parameter which specifies users login and password.

### Disconnect

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Disconnect_Scr.PNG" width="200">

To disconnect from MQTT broker call `Disconnect` function on MQTT Client.

### Subscribe

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Subscribe_Scr.PNG" width="200">

To subscribe to a topic that the client is interested in call `Subscribe` function on MQTT Client. It takes topic name (as string) and quality of service (int value) as parameters.

### Unsubscribe

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Unsubscribe_Scr.PNG" width="200">

To usubscribe from a topic call `Unsubscribe` function on MQTT Client. It takes topic name (as string) as a parameter.

### Publish

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Publish_Scr.PNG" width="200">

To publish message to MQTT broker call `Publish` function on MQTT Client. It takes [MqttMessage](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#message) structure as a parameter which specifies message content, topic, quality of service and whether message should be retained.

### Event handlers

MQTT Client can listen to several events triggered by MQTT broker during their communication.

Events are triggered when:
* Client was connected to the broker
* Client was disconnected from the broker
* Client subscribed for a certain topic
* Client unsubscribed from a certain topic
* Client message was published
* Client received message of certain topic he previously subscribed to
* Error in client-broker communication occurred

Those events can be processed by setting corresponding handlers for MQTT Client.

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Handlers_Scr.PNG" width="400">

## MQTT Data structures

### Client configuration

`MqttClientConfig` structure stores MQTT client configuration required to identify particular MQTT broker.

| Field | Type | Description |
|-|-|-|
| HostUrl | FString | Host URL |
| Port | int | Host port |
| ClientId | FString | Unique client identifier |

### Connection data

`MqttConnectionData` structure stores user credentials required to establish a connection with MQTT broker.

| Field | Type | Description |
|-|-|-|
| Login | FString | User login |
| Password | FString | User password |

### Message

`MqttMessage` structure stores data that client publishes to MQTT broker or receives from it in case corrsponding subscription exists.

| Field | Type | Description |
|-|-|-|
| Message | FString | Message content |
| Topic | FString | Message topic |
| Retain | bool | Retain flag |
| Qos | int | Quality of service |