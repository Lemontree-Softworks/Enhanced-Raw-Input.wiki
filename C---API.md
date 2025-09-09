For extended functionality, you can also communicate directly with the plugin via C++.
For the complete API, please refer to the [C++ API Documentation](https://lemontree-softworks.github.io/Enhanced-Raw-Input)

## Dependencys
To access the plugin, you must add `InputDevice` and `EnhancedRawInput` to the Private Dependencies in your `[YourProject].Build.cs`:
```C#
PrivateDependencyModuleNames.AddRange(new string[] { "InputDevice", "EnhancedRawInput" });
```

## Sample code
```C++
#include "Windows/EnhancedRawInputWindows.h"
// ...
FEnhancedRawInputWindows *EnhancedRawInputWindows = static_cast<FEnhancedRawInputWindows*>((&FEnhancedRawInputPlugin::Get())->GetEnhancedRawInput().Get());
if (EnhancedRawInputWindows)
{
	// Get connected devices
	for (auto& Device : EnhancedRawInputWindows->GetConnectedDevices())
	{
		// Or safe interface name, use FindDeviceByInterfaceName() and the HidDeviceConnectedHandler / HidDeviceDisconnectedHandler events
		UE_LOG(LogTemp, Display, TEXT("Controller: %s"), *Device.ProductName);

		if (!Device.bIsActive)
		{
			continue;
		}

		for (auto& Button : Device.Buttons)
		{
			if (Button.bIsEnabled)
			{
				UE_LOG(LogTemp, Display, TEXT("Button: %s - Pressed: %s"), *Button.KeyName.ToString(), Button.bState ? TEXT("Yes") : TEXT("No"));
			}
		}

		for (auto& Axis : Device.Axis)
		{
			if (Axis.Value.bIsEnabled && Axis.Value.HasValue())
			{
				UE_LOG(LogTemp, Display, TEXT("Axis: %s - Value: %f"), *Axis.Value.KeyName.ToString(), Axis.Value.GetValue());
			}
		}

		for (auto& Pov : Device.PoVs)
		{
			if (!Pov.bIsEnabled && !Pov.bHasChanged)
			{
				continue;
			}
   
			if (Pov.HasAxisValue())
			{
				UE_LOG(LogTemp, Display, TEXT("POV Axis: %s - Value: %f"), *Pov.KeyName.ToString(), Pov.GetAxisValue());
			}

			for (int32 i = 0; i < MaxHidPovSwitches; i++)
			{
				if (!Pov.HasButtonValue(i) && Pov.bHasChanged)
				{
					UE_LOG(LogTemp, Display, TEXT("POV Button %i: %s - Pressed: %s"), i, *Pov.ButtonKeyNames[i].ToString(), Pov.ButtonStates[i] ? TEXT("Yes") : TEXT("No"));           
				}
			}
		}
	}
}
```
