![DenTech's ICS diagram](ics.png)<br/>
*An example of a VR streaming setup that uses Internet Connection Sharing to grant the VR headset Internet access. Thanks to DenTechs for this example diagram.*

## Overview

When streaming PCVR to a capable standalone headset, Wi-Fi performance is crucial to getting a good experience. Virtual Desktop and other VR streaming solutions advise that you have the PC connected to your VR Wi-Fi via an Ethernet cable, usually placing a dedicated Wi-Fi router/AP in between the PC, and the rest of the home network. Setups that don't do this are subject to increased VR performance issues, as every Wi-Fi issue is magnified when the PC also uses Wi-Fi for streaming VR. However, there are some scenarios where the user cannot avoid using Wi-Fi for their internet connectivity. Usually the user has a spare Ethernet port, and using this, they can do an **Internet Connection Sharing (ICS)** setup with their dedicated VR router.

In an ICS setup, Windows will create a separate network on Ethernet, and "share" the Internet to it, allowing the VR headset (and router) internet access. Virtual Desktop will be able to make a direct PC connection via this network.

| Advantages | Disadvantages |
| --- | --- |
|  Ethernet-grade performance from your VR setup while using Wi-Fi for internet | Requires specific router LAN settings |
| If you have a high speed internet connection that matches your LAN speed, VR stream will not be affected by internet traffic and vice-versa | Internet will not work on VR headset when the PC or ICS is turned off |
| No need to access/change internet router settings | ICS will disable itself by default on some Windows installs, see FAQ at bottom of guide to fix this |
| ICS is considered a 'supported setup' by Virtual Desktop and you can seek help for other issues on their [Discord](http://discord.vrdesktop.net/) | |

## What You'll Need

* A **Wi-Fi router** or access point separate from your internet one, to be dedicated to VR streaming (strongly advise buying a recommended one from the list on the [Virtual Desktop Discord](http://discord.vrdesktop.net/))
* A **VR-ready PC** with a spare Ethernet interface
* A Cat5e or greater **Ethernet cable** long enough to reach your VR playspace from the PC

## Setup Procedure
You will need to know how to log into your dedicated router's web UI (or configuration interface) for this setup. The following steps use Windows 10 and an Asus RT-AX55 for example images, but the process is similar on other routers and Win 11 setups. If you're not sure, consult your router's user manual.

### Step 1 - Enable Access Point Mode
Enable "Access Point mode" or equivalent on your VR router. If the router asks for LAN IP settings, select manual/static IP and follow the next step.<br/> ![RT-AX55 AP mode example](asus-ap-mode.png)

### Step 2 - Configure Static LAN IP
Give the router the following LAN IP settings (Windows uses a fixed subnet and gateway for ICS, so these will always be the same):

|  | Setting |
| --- | --- |
| **IP** | 192.168.137.2 |
| **Subnet** | 255.255.255.0  (or /24) |
| **Gateway** | 192.168.137.1 |

**NOTE: After changing these settings, you will no longer be able to reach the router config UI. This is normal, and you will be able to reach it again after ICS is enabled.**

![RT-AX55 LAN settings example](asus-lan.png)


If you weren't already using it to configure the router, you can now plug the PC Ethernet port into a **LAN** port on the router.

### Step 3 - Enable ICS in Windows
Go into adapter options in Windows, right click on your Internet interface (usually Wi-Fi), select Properties.<br/> ![Win10 Network Connections example](ethernet-interfaces.png)

Click the Sharing tab and enable "Allow other network users to connect through this computer's Internet connection". If there is a drop down, select the Ethernet interface. Click OK.<br/> ![Win10 ICS example](sharing.png)


All done! Now when you connect your VR Headset to the Wi-Fi of the dedicated router, it will get internet access while ICS is running. You will also be able to reach the router Web UI at http://192.168.137.2/. Virtual Desktop will discover and connect to your PC normally.


## FAQ/Misc

### ICS turns itself off / setup worked but then stopped working after some time, or PC reboot
ICS will automatically, silently disable if no traffic occurs for 4 minutes or the PC is restarted. If you had a working setup but the headset Wi-Fi settings are reporting "failed to get IP address" since then, ICS has probably been disabled. To get things working again, you will have to manually untick the ICS box in the adapter settings on your PC, click OK, then re-tick it and click OK again to re-enable ICS.

To ensure ICS remains on indefinitely, follow the steps in this link: https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/ics-not-work-after-computer-or-service-restart

### Optional Static Settings for VR Headset
If you primarily use your headset for PCVR, you might not need/want to have your VR headset always connected to the internet whenever the PC is on. In the ICS setup, Windows only hands out DHCP addresses whenever ICS is enabled. If you set static IP settings for your Wi-Fi SSID within the VR Headset (*eg.* IP: 192.168.137.3, Gateway: 192.168.137.1), you can continue to use your headset for PCVR even when the VR headset has no internet access. You will need to re-enable ICS whenever you need to update the headset/apps, and Virtual Desktop requires at least one connection while the headset is online per update to verify and cache the application license.