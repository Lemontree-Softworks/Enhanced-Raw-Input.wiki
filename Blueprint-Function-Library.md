Enhanced Raw Input provides a blueprint function library for retrieving advanced information about connected devices.

![BP Functions](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-Functions.png)

## Get Connected Device Infos
![BP-GetConnectedDeviceInfos](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetConnectedDeviceInfos.png)

Retrieves information about all recognized and currently connected devices.

**Returns:**
An array of “Enhanced Raw Input Device” structures.

## Get Axis Infos For Device
![Get Axis Info For Device](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetAxisInforForDevice.png)

Retrieves information about all axis for a specific devices.

**Argument:**
Interface Name - Retrieved from “Enhanced Raw Input Device” structure.

**Returns:**
An array of "Enhanced Raw Input Axis Properties"

## Get POV Info For Device
![Get POV Info For Device](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetPOVInfoForDevice.png)

Retrieves information about all POVs / Hat Switches / D-Pads for a specific devices.

**Argument:**
Interface Name - Retrieved from “Enhanced Raw Input Device” structure.

**Returns:**
An array of "Enhanced Raw Input Pov Properties"

## Get Device Info By Interface Name
![Get Device Info By Interface Name](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetDeviceInfoByInterfaceName.png)

Retrieves information about one device, identified by interface name

**Argument:**
Interface Name - Retrieved from “Enhanced Raw Input Device” structure.

**Returns:**
"Enhanced Raw Input Device” structure, or a empty structure

## Set Device Activity
![Set Device Activity](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-SetDeviceActivity.png)

This allows recognised HID game input devices to be enabled or disabled.
By default, all devices are enabled after detection.

**Arguments:**

Interface Name - Retrieved from “Enhanced Raw Input Device” structure.

Is Active - Whether or not the device is active and processed

**Retruns:**
True if "Interface Name" specifies a valid, detected device.

## Set Multi Controller Id

‘Set Multi Device mode’ must be activated in the settings.

![Set Multi Device Idt](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-SetMultoControllerId.png)

Assigns a specific device to the corresponding controller (Enhanced Raw Input Device [id]). 0 based. 

**Returns:** ‘True’ if the id was successfully set

**Arguments:**

Interface Name - Retrieved from “Enhanced Raw Input Device” structure.

Id: 0 based ID

## Get Enhanced Raw Input Blueprint
![Get Enhanced Raw Input Blueprint](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/GetEnhancedRawInputBlueprint.png)

**Returns:**
A "ready to use"  "Enhanced Raw Input Blueprint" object to receive Device connected/disconnected events. See [below](#enhanced-raw-input-blueprint-class)

## Get Device Info By User Id And Device Id
![Get Device Info By UserId And Device Id](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetDeviceInforByUserAndDeviceId.png)

Retrieves information about one device, identified by user and device id.

**Argument:**
Platform user and device id

**Returns:**
"Enhanced Raw Input Device” structure, or a empty structure

This function is useful for determining which device has just connected or disconnected in the case of a “OnInputDeviceConnectionChange” event.

**Example:**

![Example](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-DeviceChangedExample.png)

# Enhanced Raw Input Blueprint Class

Class for subscribing to ‘Device connected’ and ‘Device disconnected’ events
Useful for obtaining separate events or when the [Use Shared Device](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Settings#use-shared-device) option is enabled.

## Device Connected Handler
![Device Connected Handler](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/DeviceConnectedEvent.png)

Event when a device is connected 
Parameter: FString: InterfaceName

## Device Disconnected Handler
![Device Disconnected Handler](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/DeviceDisconnectedEvent%20.png)

Event when a device is disconnected 
Parameter: FString: InterfaceName

Example:
![Event Example](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/Event-Example.png)

 
