### Can I use “Enhanced Raw Input” simultaneously with other input plugins, e.g. XInput for Xbox controllers?
Yes. To prevent controllers from being registered twice, you must enter the Xbox controller, for example, under [Excluded Controllers](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Settings#excluded-controllers) in the settings so that it is not processed by “Enhanced Raw Input.” 
Alternatively, [Register All Devices](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Settings#register-all-devices) can be deactivated and only the controllers entered under [Device Configurations](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Settings#device-configurations) will be processed. However, no default configuration (Vendor ID and Product ID = 0) may be set.
If all inputs are to run via ‘Enhanced Raw Input’, all other ‘Input Device’ plugins should be deactivated, especially XInput and Dualshock.       

### I used the Blueprint functions [Get Connected Device Info](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Blueprint-Function-Library#get-connected-device-infos) and [Get Device Info By User Id And Device Id](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Blueprint-Function-Library#get-device-info-by-user-id-and-device-id), but I only get empty strings or the same cryptic value as for “Interface Name” in the fields "Manufacturer", “Serial Number” or “Product Name”. Is this a bug?

No. Unfortunately, some drivers do not provide values for this. For devices connected via Bluetooth, the Windows Bluetooth stack writes the interface name here for all values.

### Epic's “Raw Input” offers up to 24 axes and 96 buttons, while “Enhanced Raw Input” offers only 8 axes but 128 buttons. Why the difference?
Windows only supports 8 axes, 128 buttons, and 4 POVs. I am not aware of any joysticks/gamepads/etc. that support more axes under Windows. If anyone knows of such a device, please open an [Issue](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/issues).

### Does “Enhanced Raw Input” also work with wireless controllers, e.g. those connected via Bluetooth?
Yes, establishing and disconnecting a connection is also recognized correctly.

### I entered the vendor and product ID for my device as they appear in the Windows Device Manager. However, ‘Enhanced Raw Input’ does not recognise it. Why?

The vendor and device ID must be entered in decimal format. Unfortunately, the Unreal Editor does not allow hexadecimal numbers in the settings.

Some devices create a ‘virtual’ device with a different product ID for HID. 
The Xbox controller, for example, cannot use HID, only XInput. A virtual HID device with vendor ID 0x45e (1118) and product ID 0x2ff (767) is, so to speak, connected in between. 
The correct IDs can be displayed using the console command `showdebug enhancedrawinput` and the enabled setting [Register All Devices](https://github.com/Lemontree-Softworks/Enhanced-Raw-Input/wiki/Settings#register-all-devices).

