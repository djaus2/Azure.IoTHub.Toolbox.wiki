As per the previous post, it is intended that repository extends the list of Azure IoT Hub features implemented in the [djaus2/AzDeviceStreaming](https://github.com/djaus2/AzDeviceStreaming) repository. The following is a list of possible extensions that can be added in this repository, not in any particular order:
* [DONE] Remove client side (user) Console apps as well as the Background IoT-Core Service app.
_Comment:_ An aim of this toolbox is to provide the UWP as the client side app to trigger IoT Hub functionality and to display results. The related aim is to provide a suite of apps that can be directly deployed to IoT devices, including deployment orchestrated by the UWP app.
* [DONE] Implement the ["Control a device connected to an IoT hub" Quickstart](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-control-device-dotnet) functionality.
* [DONE] Publish app to MS Store [Link](https://www.microsoft.com/en-au/p/azureiothubtoolbox/9pmcf9clttwz?activetab=pivot:overviewtab)
* Demonstrate the [IOT Hub SSHH/RDP Device Proxy Quickstart](https://docs.microsoft.com/en-us/azure/iot-hub/quickstart-device-streams-proxy-csharp) functionality
* Extend the AzDeviceStream class library to other langauages, especially C for ther Azure Sphere
    * Get Device Streaming running on an Azure Sphere
* An Xamarin app to implement many of the client side (user) features of the UWP app.
* [STARTED] A suite of IoT apps running on devices such as the RPI (running IoT-Core AND running Raspbian etc) to interact with sensors and actuators on the device.
    * Done as .NET Core app that has been built for various OS and CPUs. 
    * Stored on blog and copied to app when required.
    * .NET Core apps are deployed as copy folder to target as Standalone apps.
* [DONE] Infrastructure to orchestrate the deployment of these apps directly, from the client side(user) app. 
    * Now in-app.
* Azure IoT Hub Edge support
* More coming.. Suggestions? Place an Issue.


_**Previous:**_   [AzDeviceStreaming Features](https://github.com/djaus2/Azure-IoT-Hub-Workbench/wiki/Repository-Roadmap---The-story-so-far)

![The roadmap](https://github.com/djaus2/Azure-IoT-Hub-Workbench/blob/master/media/roadmapfooter.png)
