32feet support for macOS includes two levels:-

Low-level Classic Bluetooth access is provided via the [IOBluetooth](IOBluetooth) framework in the OS. Xamarin.Mac doesn't provide a mapping for this API so we have created a binding library which exposes this API to Xamarin. The latest version can be [downloaded from NuGet](https://www.nuget.org/packages/InTheHand.IOBluetooth/).

The high-level 32feet API uses the IOBluetooth package and will automatically add it as a dependency for macOS projects.