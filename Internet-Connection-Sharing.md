![Thanks to DenTechs for this example diagram.](ics.png)<br/>
*An example of a VR streaming setup that uses Internet Connection Sharing to grant the VR headset Internet access. Thanks to DenTechs for this example diagram*

## Overview

An **"Internet Connection Sharing" (ICS) setup** is recommended when you have to use Wi-Fi to connect to the internet on your VR-ready PC, but want to use the Ethernet port on the PC with a dedicated router to get good VR performance. Windows will create a separate network and behave as a router, sharing the Wi-Fi internet connection to the ethernet port, granting the VR headset internet access. The VR stream itself will have a direct PC connection via this network, but will still be able to reach the internet.

You will need to know how to log into your dedicated router's web UI (or configuration interface) for this setup.

| Advantages | Disadvantages |
| --- | --- |
|  Ethernet-grade performance from your VR setup | Requires specific router LAN settings |
| VR stream will not be affected by internet traffic and vice-versa | Internet will not work on HMD when the PC is turned off |
| No need to access/change internet router settings | ICS will disable itself by default on some Windows installs, see note at bottom of guide to fix this |
| ICS is considered a 'supported setup' by Virtual Desktop and you can seek help for other issues on their [Discord](http://discord.vrdesktop.net/) | |

## What You'll Need

* A VR-dedicated **Wi-Fi router** or access point (strongly advise buying a recommended one from the list on the [Virtual Desktop Discord](http://discord.vrdesktop.net/))
* A **VR-ready PC** with a spare Ethernet interface
* A Cat5e or greater **Ethernet cable** long enough to reach your VR playspace from the PC

## How To Setup
The following steps use Windows 10 and an Asus RT-AX55 for example images, but the process is similar on other routers and Win 11 setups:

1. Enable "Access Point mode" or equivalent on your VR router. If the router asks for LAN IP settings, select manual/static IP and follow the next step.<br/> ![RT-AX55 AP mode example](asus-ap-mode.png)
2. Give the router the following LAN IP settings (Windows uses a fixed subnet and gateway for ICS, so these will always be the same):

|  | Setting |
| --- | --- |
| **IP** | 192.168.137.2 |
| **Subnet** | 255.255.255.0  (or /24) |
| **Gateway** | 192.168.137.1 |

![RT-AX55 LAN settings example](asus-lan.png)

3. If you weren't already using it to configure the router, you can now plug the PC Ethernet port into a LAN port on the router.

4. Go into adapter options in Windows, right click on your Internet interface (usually Wi-Fi), select Properties.<br/> ![Win10 Network Connections example](ethernet-interfaces.png)
5. Click the Sharing tab and enable "Allow other network users to connect through this computer's Internet connection". If there is a drop down, select the Ethernet interface. Click OK.<br/> ![Win10 ICS example](sharing.png)

You're done! Now when you connect your VR Headset to the Wi-Fi of the dedicated router, it will get internet access while ICS is running. You will also be able to reach the router Web UI at http://192.168.137.2/. Virtual Desktop will discover and connect to your PC normally.

**Note**: ICS will automatically, silently disable if no traffic occurs for 4 minutes or the PC is restarted. If you have a formerly working setup that starts reporting "failed to get IP address" next time you start your headset, this is probably what is happening. To get things working again, you will have to manually untick the ICS box in the adapter settings on your PC, click OK, then re-tick it and click OK again to re-enable ICS.

To ensure ICS remains on indefinitely, follow the steps in this link: https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/ics-not-work-after-computer-or-service-restart