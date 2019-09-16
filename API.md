# MQTT Utilities plugin API description


**MQTT Client Interface**
* [Creating MQTT Client](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#mqtt-client)
* [Connect](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#connect)
* [Disconnect](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#disconnect)
* [Subscribe](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#subscribe)
* [Unsubscribe](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#unsubscribe)
* [Publish](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#publish)
* [Event handlers](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/wiki/API#event-handlers)

## MQTT Client Interface

MQTT Client Interface represents the object that handles all communication with MQTT broker. It provides a set of methods that allow performing basic operations defined in MQTT protocol.

### Creating MQTT Client

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/CreateInterface_Scr.PNG" width="200">

To create MQTT client call `CreateMqttClient` function. It takes `MqttClientConfig` structure as a parameter which specifies client settings like host URL, port number, client ID.

### Connect

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Connect_Scr.PNG" width="200">

To establish connection with MQTT broker call `Connect` function on MQTT Client Interface object. Client connects to broker which was specified by `MqttClientConfig` structure during its creation. The function takes `MqttConnectionData` structure as a parameter which specifies users login and password.

### Disconnect

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Disconnect_Scr.PNG" width="200">

### Subscribe

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Subscribe_Scr.PNG" width="200">

### Unsubscribe

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Unsubscribe_Scr.PNG" width="200">

### Publish

<img src="https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/Publish_Scr.PNG" width="200">

## Event handlers