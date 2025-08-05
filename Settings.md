## General Settings

![General Settings](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/Settings.png)

### Register All Devices
When enabled, all connected HID joystick/gamepad devices are registered and handled, except those listed under “Excluded Controllers”.
When not enabled, only devices with a valid vendor and product id, listed under “Device Configurations”, are handled. */

### Excluded Controllers
Controllers specified here are not handled. 
Only useful when "Register All Devices" is enabled and if certain devices are to be handled by another device-specific plugin, e.g. XInput or Dualshock devices.

	
### Auto Assign Controllers
When enabled, axes, buttons, and POVs are automatically assigned.
This default configuration can be overwritten by creating a configuration with an empty PID and VID (0) 
or an individual configuration with the vendor and product id of a specific controller.
If not activated, a default or individual configurations MUST be created.

### Revieve Controller Inputs In Background
When enabled the application recieves always inputs from the controllers, even when window is in background. */

### Device Configurations

List of bindings to apply based on VID and PID, these are applied in order. 
To set a default, add an entry with empty (0) VID and PID and at the end of the array

## Axis Settings
![AxisConfigurations](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/Settings-Axis.png)

### Enabled
Whether the axis is enabled.

### HID Usage
Which “HID Usage” is assigned to this axis.

### Key
Which key to emit the values from this axis to.

### Inverted
Whether the value of the axis as supplied from the driver should be inverted.

### Type
Output type of this axis: Raw: Values from HID driver (use "GetAxisInfo” to obtain the exact value), Gamepad: -1 to +1, Axis: 0 to +1

### Offset
The amount to offset the axis value by to get the desired range (note that this offset is applied after the value has been inverted).

## Button Settings
![Button Settings](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/Settings-Button.png)

### Enabled
Whether the axis is enabled.

### Key
Which key to emit the values from this Button to.

## POV Settings
![POV Settings](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/blob/main/images/Settings-POV.png)

### Enabled
Whether the POV is enabled.	

### Button Keys
Which 4 buttons should be assigned to this POV switch. Order: Top, right, bottom, left (Clockwise). 

### Axis Key
Which key to emit the values from this axis to. 

### Axis Inverted
Whether the value of the axis as supplied from the driver should be inverted.

### Output Type
Output type of this axis: Raw: Values from HID driver, Gamepad: -1 to +1, Axis: 0 to + 1, POV: Centidegrees 1 - 36000 

### Axis Offset
The amount to offset the axis value by to get the desired range (note that this offset is applied after the value has been inverted).
	