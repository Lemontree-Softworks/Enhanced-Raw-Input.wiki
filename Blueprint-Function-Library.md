# Blueprint Function Library

Enhanced Raw Input provides a blueprint function library for retrieving advanced information about connected devices.

![BP Functions](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-Functions.png)

## Get Connected Device Infos
![BP-GetConnectedDeviceInfos](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetConnectedDeviceInfos.png)

Retrieves information about all recognized and currently connected devices.

**Returns:**
An array of “Enhanced Raw Input Device” structures.

## Get Axis Info For Device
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

## Get Device Info By User Id And Device Id
![Get Device Info By UserId And Device Id](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-GetDeviceInforByUserAndDeviceId.png)

Retrieves information about one device, identified by user and device id.

**Arguments:**
Platform user and device id

**Returns:**
"Enhanced Raw Input Device” structure, or a empty structure, check "Interface name"

This function is useful for determining which device has just connected or disconnected in the case of a “OnInputDeviceConnectionChange” event.

**Example:**

![Example](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/BP-DeviceChangedExample.png)