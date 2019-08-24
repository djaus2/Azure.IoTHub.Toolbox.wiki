This repository is an expansion of the Azure IoT Hub functionality of the [djaus2/AzDeviceStreaming](https://github.com/djaus2/AzDeviceStreaming) GitHub repository which was focused upon the DeviceStreaming functionality. The object of that repository was to mimic the [Azure Device Streaming Quickstart](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-device-streams-echo-csharp) from Microsoft Docs in that:
* The Device Streaming client and server functionality of the Quickstart .Net Core sample apps was refactored into a reusable .Net Standard class library.
* It provides a UWP app that could act as either/or both ends of Device Streaming, the user end and the (IoT) device.
* It provides a structured guide for a user to create an Azure IoT Hub and to extract the required meta information from the hub for the Device Streaming functionality and to feed those parameters back into the app
    * Where possible the Hub creation was done in-app using APIs and where not possible was done using Azure CLI scripts in PowerShell.
* The UWP app is architected such that the Azure functionality is encapsulated in the refactored .Net Standard Class library, and other additional libraries are also .Net Standard.
* The UWP app is published in the Microsoft Store as [AzDeviceStreamingApp](https://www.microsoft.com/en-au/p/azdevicestreamingapp/9pb5b7nsjc3f).
>> **This meant that a user can quickly get up and running with Device Streaming.**
* The repository also provides apps in .Net Core and UWP for running either end of the Stream as Console apps. 
    * UWP Background apps for same are also included for running on a Windows 10 IoT-Core device (such as a Raspberry Pi).
* Whilst the Device Streaming QuickStart functionality was for the device, potentially remote, just to echo the string content that the user app sent to it via the IoT Hub, the app's functionality (and the Console Device apps) has a number of Device Function options:
    1. Echo
    1. Uppercase
    1. Send back the requested environment value (Temperature, Pressure, ..) These value were fixed though
    1. Send back simulated environment data ( with values randomly set on each call with a specified range, and including alters, as per the Telemetry Quickstart below.
* The [Azure IOT Hub Telemetry Quickstart](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-send-telemetry-dotnet) functionality was also added to the GitHub Repository (but not to the Store app (yet)).
* A change was made to the functionality in both the Telemetry example and the Device Streaming function point 4, such that the device gets live data from a web data source, for capital cities around the world on a rotational basis.

_**Next:**_   [Possible Extensions](https://github.com/djaus2/Azure-IoT-Hub-Workbench/wiki/Repository-Roadmap:-Future-Extensions)

![The roadmap](https://github.com/djaus2/Azure-IoT-Hub-Workbench/blob/master/media/roadmapfooter.png)