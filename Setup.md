# MQTT Utilities plugin setup

Follow these steps to use MQTT Utilities plugin in your project.

### 1. Installing the plugin

Run Epic Games Launcher and go to _Unreal Engine -> Marketplace_ section. Type "MQTT Utilities" in a search field and hit Enter. Select MQTT Utilities plugin by Nineva Studios and proceed with buying the product. After completing the purchase and downloading the plugin open your project in Unreal Engine Editor.

Alternatively, you can add MQTT Utilities plugin to your project manually. To do that, create _Plugins_ folder in your project root directory and copy plugin to it. Then open your project in Unreal Engine Editor.

### 2. Enabling the plugin in Unreal Engine project

To start using MQTT Utilities Plugin in your project go to Unreal Engine Editor _Edit -> Plugins -> Code Plugins_ screen and make sure that MQTT Utilities is enabled.

![Enable plugin](https://github.com/NinevaStudios/MqttUtilities-UnrealEngine/blob/master/Resources/PluginSetup_Scr.png)

Now you should be able to use plugin functionality in blueprints.

To use it in C++ projects add MqttUtilities module dependency to your project `*.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { "Core", ... , "MqttUtilities" });
```
