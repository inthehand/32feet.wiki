# 32feet.NET - User's Guide / Tutorial / Examples
Version 3.7, April 2017

* [Class Library documentation](http://inthehand.github.io)
* [Old Home Page](Legacy-Home)

## Introduction

There are generally five ways an application might want to use Bluetooth:

**1. Make a direct data connection**
Where the program connects directly to a Bluetooth RFCOMM service, and sends and receives the raw data for that connection.  See section [General Bluetooth Data Connections](#user-content-general-bluetooth-data-connections) below.  The **BluetoothClient** provides the **Stream** to read and write on -- there is no need to use virtual COM ports and the System.IO.Ports.SerialPort class.  The server side function can also be provided.  Our recommendation is that only if you are setting up the connection for a separate program that uses COM ports do you need to use virtual COM ports, see 1b.

**1b. Virtual Serial Port**
If however you have a separate third-party application that needs to use a virtual COM port then it is not quite so simple and direct.  See [Bluetooth Serial Ports](Bluetooth-Serial-Ports).

Note that RFCOMM/SPP only allows one connection from a remote device to each service.  So do not use BluetoothClient and a virtual Serial port to connect to the same service at the same time; the second one will fail to connect.

**2. Do an OBEX transfer**
Where the program is an OBEX client and connects to a server, and sends (PUTs) or GETs a file/object.  The server side function can also be provided.  See section [OBEX](#user-content-OBEX) below.

**3. Have the Bluetooth stack and/or the OS connect to and use a remote service**
Common services for this case are where the service is Headset/Handsfree/A2DP, or networking for instance.  Here we do not want the program to connect directly to those services, as we wouldn’t know what to do with the raw bytes, but instead want the OS to send audio to the headset, or form a network connection with an access-point or similar.  See section [#Connecting to Bluetooth Services](#user-content-connecting-to-bluetooth-services) below.

**4. Make a direct data connection using the L2CAP protocol**
Where the program connects directly to a Bluetooth L2CAP service, and sends and receives the raw data for that connection.  We have pre-release support for this on some platforms see section [#Bluetooth L2CAP](#user-content-L2CAP) below,

**5. Check whether a particular device is in range**
The best way to do this is to attempt to open a connection to a service on the device and see if it succeeds.  One service that is always present is SDP so do a fake SDP query, see section [#Testing if a device is in range](#user-content-testing-if-a-device-is-in-range) below.  If a device comes into range but neither it nor the local device attempt a connection nor are running discovery, then neither will know they are in range.

As noted there, we have support for most of those currently.  See [Bluetooth Profiles and 32feet.NET.html](http://www.alanjmcf.me.uk/comms/bluetooth/Bluetooth%20Profiles%20and%2032feet.NET.html) for information on what services use which method.

For device discovery see the section under [#General Bluetooth Data Connections](#user-content-general-bluetooth-data-connections) below.

## Contents
* [Supported Hardware and Software](Supported-Hardware-and-Software)  
    * [Microsoft](Microsoft)  
        * [Windows Store Apps](Windows-Store-Apps)  
        * [Windows Phone 8](Windows-Phone-8)  
        * [Stack Identification](Stack-Identification) (preliminary)  
        * [Switching any dongle to the Microsoft stack](Switching-any-dongle-to-the-Microsoft-stack)  
        * [Broadcom/Widcomm](Broadcom)
	* [BlueSoleil](BlueSoleil)
	* [BlueZ on Linux](BlueZ-on-Linux)  
    * [macOS](macOS) (in-development)
	* [Stonestreet One Bluetopia](Stonestreet-One-Bluetopia)
	* [Android](Android) (alpha)
	* [Feature support table](Feature-support-table)

* [Multi-stack Support](Multi-stack-Support)
* [Referencing the library](Referencing-the-library)
* [Visual Basic Samples](Visual-Basic-Samples)
* [Sample programs](Sample-programs)
* [OBEX](OBEX) <a name="OBEX"></a>
	* [Behaviour From Servers](Behaviour-From-Servers)
	* [Server-side](Server-side)
		* [One Active Server](One-Active-Server)
	* [Brecham.Obex](Brecham.Obex)
* [General Bluetooth Data Connections (RFCOMM)](General-Bluetooth-Data-Connections)<a name="general-bluetooth-data-connections"></a>
	* [Discovery](Discovery)
		* [Asynchronous Device Discovery](Asynchronous-Device-Discovery)
	* [DeviceName and Discovery](DeviceName-and-Discovery)
	* [Bluetooth Server-side (RFCOMM)](Bluetooth-Server-side)
	* [Errors](Errors)
	* [Stream.Read](Stream.Read)
	* [Connected Property](Connected-Property)
	* [RFCOMM Control Information](RFCOMM-Control-Information)
* [Connecting to Bluetooth Services](Connecting-to-Bluetooth-Services) <a name="connecting-to-Bluetooth-services"></a>
* [General IrDA Connections](General-IrDA-Connections)
* [Bluetooth Settings](Bluetooth-Settings)
	* [Peer Device Information](Peer-Device-Information)
	* [Local Radio Information](Local-Radio-Information)
* [Bluetooth Serial Ports](Bluetooth-Serial-Ports)
	* [Getting Virtual COM Port Names](Getting-Virtual-COM-Port-Names)
* [Bluetooth Security](Bluetooth-Security)
	* [BluetoothWin32Authentication](BluetoothWin32Authentication)
* [Bluetooth SDP](Bluetooth-SDP)
	* [Creating Records](Creating-Records)
	* [Connect by Service Name](Connect-by-Service-Name)
	* [Manual Record Creation](Manual-Record-Creation)
* [Testing if a device is in range](Testing-if-a-device-is-in-range) <a name="testing-if-a-device-is-in-range"></a>
* [Bluetooth L2CAP](Bluetooth-L2CAP) <a name="L2CAP"></a>
* [BluetoothWin32Events](BluetoothWin32Events)
* [32feet.NET and shells](32feet.NET-and-shells), including PowerShell
