# General Bluetooth Data Connections

For RFCOMM connections, the library includes the **BluetoothClient**, **BluetoothAddress**, **BluetoothEndPoint**, and **BluetoothListener** classes.  So, to connect to an RFCOMM/SPP service on a particular peer device, use code like the following.  This creates a sockets-like connection which is accessed through a .NET [System.IO.Stream](msdn.microsoft.com/library/system.io.stream) for read and write.  It does _not_ create a virtual COM port, see [Bluetooth Serial Ports](Bluetooth-Serial-Ports) for that case.

{code:vb.net}
Class MyConsts
  Shared ReadOnly MyServiceUuid As Guid _
    = New Guid("{00112233-4455-6677-8899-aabbccddeeff}")
End Class

   Dim addr As BluetoothAddress _
     = BluetoothAddress.Parse("001122334455")
   Dim serviceClass As Guid
   serviceClass = BluetoothService.SerialPort
   ' - or - etc
   ' serviceClass = MyConsts.MyServiceUuid
   '
   Dim ep As New BluetoothEndPoint(addr, serviceClass)
   Dim cli As New BluetoothClient
   cli.Connect(ep)
   Dim peerStream As Stream = cli.GetStream()
   peerStream.Write/Read ...

e.g.
   Dim buf(1000) As Byte
   Dim readLen as Integer = peerStream.Read(buf, 0, buf.Length)
   If readLen = 0 Then
      Console.WriteLine("Connection is closed")
   Else
      Console.WriteLine("Recevied {0} bytes", readLen)
   End If
{code:vb.net}
{code:c#}
class MyConsts
{
    static readonly Guid MyServiceUuid
      = new Guid("{00112233-4455-6677-8899-aabbccddeeff}");
}

    BluetoothAddress addr
      = BluetoothAddress.Parse("001122334455");
    Guid serviceClass;
    serviceClass = BluetoothService.SerialPort;
    // - or - etc
    // serviceClass = MyConsts.MyServiceUuid
    //
    var ep = new BluetoothEndPoint(addr, serviceClass);
    var cli = new BluetoothClient();
    cli.Connect(ep);
    Stream peerStream = cli.GetStream();
    peerStream.Write/Read ...

e.g.
    byte[]() buf = new byte[1000](1000);
    int readLen = peerStream.Read(buf, 0, buf.Length);
    if (readLen == 0) {
        Console.WriteLine("Connection is closed");
    } else {
        Console.WriteLine("Recevied {0} bytes", readLen);
    }
{code:c#}
The Service Class Id should be changed to suit the service you are connecting too, e.g. your custom UUID/Guid, **BluetoothService.ObexObjectPush**, **BluetoothService.PhonebookAccessPse**, etc.  (Do _**not**_ use **BluetoothService.RFCommProtocol** that is pointless, BluetoothClient **always** uses RFCOMM).

A connection can also be made to a particular Port number (RFCOMM Channel number) by setting the port in the **BluetoothEndPoint**.  There are also cases where the service identifies itself not by a unique Service Class Id but by a particular Service Name, for instance when a device has multiple virtual serial port services then the correct one can be identified by its name.  In that case see the [Connect by Service Name](Connect-by-Service-Name) section in the [SDP](SDP) chapter.

Note that RFCOMM/SPP only allows one connection from a remote device to each service.  So do not use BluetoothClient and a virtual Serial port to connect to the same service at the same time; the second one will fail to connect. {"[1](1)"}

Note that creating a **BluetoothClient** or **BluetoothListener** connection does _not_ create a virtual Serial Port that other applications can use.  If you need a virtual COM port for another application to read and write from then see [Bluetooth Serial Ports](Bluetooth-Serial-Ports).

[Discovery](Discovery)
[DeviceName and Discovery](DeviceName-and-Discovery)
[Bluetooth Server-side](Bluetooth-Server-side)
[Errors](Errors)
[Stream.Read](Stream.Read) and the Number of Bytes Returned
[Connected Property](Connected-Property)
[RFCOMM Control Information](RFCOMM-Control-Information)

### Notes
{"[1](1)"} The one RFCOMM connection is a protocol limitation. TCP/IP has port numbers on source and destination ends and thus can support multiple connections, RFCOMM has only the remote channel number so only can support one connection.

If you need multiple connection and are in control of the 'server' device then have the service listen on two (or more) RFCOMM channels so the client can connect to different channel numbers.