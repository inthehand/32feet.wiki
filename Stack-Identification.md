We will use two ways to identify which Bluetooth stack is installed on (desktop) Windows.  Firstly how the stack's Control Panel appears, and secondly how the components appear in Device Manager.

To visually identify which stack is installed see:- 
* [https://peterfoot.net/2005/01/20/visually-identify-your-bluetooth-stack/](https://peterfoot.net/2005/01/20/visually-identify-your-bluetooth-stack/)
* [http://32feetnetdev.wordpress.com/2011/02/03/how-stacks-show-radio-version/](http://32feetnetdev.wordpress.com/2011/02/03/how-stacks-show-radio-version/)  
* [http://www.bluecove.org/bluecove-examples/bluetooth-stack.html](http://www.bluecove.org/bluecove-examples/bluetooth-stack.html)

## Microsoft
In Device Manager the parent node is named **Bluetooth Radios**.

![Microsoft Bluetooth node named "Bluetooth Radios" in Device Manager](StackIdentification_MSFT_Dev_Mgr_on_Win7.PNG)

![Device info](Stack Identification_629260)

The Control Panel is named **Bluetooth Devices**.  However in Windows 7 this isn't visible but is reached through the standard "Devices and Printers" view.

**Window 7**
![Microsoft Bluetooth Control Panel in Windows 7 via named "Devices and Printers"](Stack Identification_Win7 D&P BtCpl 80pc.png)
**Window XP**
![Microsoft Bluetooth Control Panel is named "Bluetooth Devices"](Stack Identification_MSFT in Ctrl Panels, on XP.png)

## Widcomm/Broadcom
In Device Manager the parent node is named **Bluetooth Devices**.

![Widcomm node named "Bluetooth Devices" in Device Manager](Stack Identification_Widcomm Dev Mgr, v5.5 on XP.PNG)

The Control Panel is named **Bluetooth Configuration**.

![Widcomm Control Panel is named "Bluetooth Configuration"](Stack Identification_Widcomm in Ctrl Panels.PNG)

## BlueSoleil
In Device Manager the parent node is named **Bluetooth USB**.

![BlueSoleil parent device node named "Bluetooth USB"](Stack Identification_BlueSoleil in Win7n.png)

There is no Control Panel item.

(TODO)

## Toshiba
TODO