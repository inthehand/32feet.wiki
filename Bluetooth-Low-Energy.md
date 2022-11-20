## Introduction

Low Energy uses the Generic Attribute Profile to support a hierarchy of Read/Write/Notify operations on a set of Characteristics rather than using a constantly open stream like classic Rfcomm connections. [[Many services are available|Bluetooth LE Services]], both those defined by the Bluetooth SIG and third-parties.

## Platforms

Bluetooth Low Energy is supported on Windows 8.1 and later, iOS, macOS, tvOS, Android, Tizen and other platforms. Capabilities vary depending on OS and version. 32feet has a library for Bluetooth LE - InTheHand.BluetoothLE.

### Android

Add
``
    <uses-permission android:name="android.permission.BLUETOOTH" />
``
to your AndroidManifest. If you want to allow discovery in the app use
```
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
too. You'll need to request location permission from the user via:-
```
    RequestPermissions(new string[] { Manifest.Permission.AccessCoarseLocation, Manifest.Permission.BluetoothAdmin }, 1);       
```
If your app requires Fine Location too, just request one of these permissions, Bluetooth will work with either but Coarse Location is the minimum required.

### iOS

You must add a display prompt for "**NSBluetoothPeripheralUsageDescription**" to your info.plist. On the latest iOS versions also use "**NSBluetoothAlwaysUsageDescription**" to use Bluetooth LE for foreground or background use.

### Windows

Windows 10 supports Bluetooth LE with support for acting as a GATT Server, and discovering and interacting with unpaired devices. You must declare the "**bluetooth**" capability to use any Bluetooth LE functionality in your application.

* [Intro to Bluetooth LE Explorer - Part 1 of 3](https://channel9.msdn.com/Events/Build/2017/P4177)
* [Unpaired Bluetooth LE Device Connectivity - Part 2 of 3](https://channel9.msdn.com/Events/Build/2017/P4178)
* [Bluetooth GATT Server - Part 3 of 3](https://channel9.msdn.com/Events/Build/2017/P4179)