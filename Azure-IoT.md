# Azure IoT
The Internet of Things fizzled out as a consumer approach, but it has found its niche in industrial automation. Wherever you have large numbers of devices of known origin, with staff responsible for provisioning and maintaining them, you have a context where IoT can produce immense benefit.

## Specific Services
Azure IoT services let you connect devices to an application running in the Azure cloud, and then monitor and manage them:

### Azure IoT Hub
This creates connections between an IoT device and your cloud estate. It will normally be used with [Event Hub](Azure-Integration-EventHub), which lets you send data into your estate.

### Azure IoT Central
A control panel and dashboard for your IoT devices.

It does _not_ use [Event Grid](Azure-Integration-EventGrid) to send commands out to IoT devices; it sends those messages out to your IoT devices directly; likewise, they send messages and updates directly back to it. But it does use [Event Grid](Azure-Integration-EventGrid) to keep the rest of your cloud estate informed of what's going on.

Note that not all cloud estates using IoT will use IoT Central. Especially when you're dealing with sensor networks (such as those used in weather prediction and monitoring), sometimes you only need IoT Hub, and perhaps IoT Edge.

### Azure IoT Edge
IoT Edge allows you to run logic from your cloud estate on the IoT device itself. A factory robot, a ship at sea, a security camera, a wind turbine (running predictive maintenance logic): they'll run the application locally, for lower latency and to be able to run it without a connection; then they'll sync up with your estate when they can, through IoT Hub, which will update the rest of the estate through [Event Grid](Azure-Integration-EventGrid) or the [Service Bus](Azure-Integration-ServiceBus).