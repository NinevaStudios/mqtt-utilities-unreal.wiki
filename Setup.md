# Plugin setup

To use MQTT Utilities Plugin in your project go to Unreal Editor _Edit -> Plugins -> Code Plugins_ screen and make sure that MQTT Utilities is enabled.

![Enable plugin](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/PluginSetup_Scr.png)

Now you should be able to use plugin functionality in blueprints.

To use it in C++ projects add MqttUtilities module dependency to your project `*.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { "Core", ... , "MqttUtilities" });
```
