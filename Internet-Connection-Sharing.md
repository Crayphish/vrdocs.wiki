![DenTech's ICS diagram](ics.png)<br/>
*An example of a VR streaming setup that uses Internet Connection Sharing to grant the VR headset Internet access. Thanks to DenTechs for this example diagram.*

## Overview

When using Streaming VR, you need a strong connection between your headset and PC to get a good quality, reliable VR experience. This generally means you cannot use your PC's Wi-Fi connection for VR and internet, because it will degrade the stream.

If you have no choice but to use your PC's Wi-Fi for internet, you can still use your PC's ethernet port and either a separate, dedicated Wi-Fi router (for Wireless VR), or a USB-C to Ethernet adapter (for Wired VR) plugged directly into the PC ethernet, and use Window's "Internet Connection Sharing" feature, which causes Windows to behave like a Router. This will give you good quality VR performance, and still enough internet for the headset's internet functions to continue to operate.

## What You'll Need

* (For Wireless VR) A **Wi-Fi router** or access point separate from your internet one **OR**<br/> (For Wired VR) A **USB-C to Ethernet Adapter** to plug your headset directly into your PC.<br/> Check the [Virtual Desktop Discord](http://discord.vrdesktop.net/) for recommendations for either piece of hardware.
* A **VR-ready PC** with an unused Ethernet interface
* A Cat5e or greater **Ethernet cable** long enough to reach your VR playspace or headset from the PC


## Setup Procedure

You will need to know how to log into your dedicated router's web UI (or configuration interface) for this setup. The following steps use Windows 10 and an Asus RT-AX55 for example images, but the process is similar on other routers and Win 11 setups. If you're not sure, consult your router's user manual.



### Step 1 - Set your Router to Access Point Mode
**(Skip straight to Step 2 if you are setting up a USB-C Ethernet Wired connection)**

Enable "Access Point mode" or equivalent on your VR router.<br/> ![RT-AX55 AP mode example](asus-ap-mode.png)
After enabling this feature, many routers will warn that the web interface address will change or become unavailable and you will lose access to the Web interface after enabling the setting. This is normal until Step 5.

🌏


### Step 2 - Enable Internet Connection Sharing in Windows
Press the Win Key + R to open the Run box, and type "ncpa.cpl" without quotes and click OK.<br/> ![Run ncpa.cpl dialog example](run.png)


Right click on your Internet interface **(usually Wi-Fi)**, select Properties.<br/> ![Win10 Network Connections example](ethernet-interfaces.png)

Click the Sharing tab and enable "Allow other network users to connect through this computer's Internet connection". If there is a drop down, select the Ethernet interface. Click OK.<br/> ![Win10 ICS example](sharing.png)

*If there is no "Home networking connection" drop down, it means you only have two interfaces and Windows already knows which one you want to share to, so you only need to click the check box.*

🌏


### Step 3 - Enable ICS to persist across reboots, sleep, or 4 minute timeout

By default, ICS will silently disable itself if the computer goes to sleep, is restarted, or 4 minutes pass with no traffic on the ethernet port. It also seems to disable itself if the connection is unplugged. **It does not untick the sharing box, and will still claim the connection is being shared in the Windows Network settings.** This step is generally necessary for USB-C Ethernet Setups as the adapters often 'unplug' while they start up.

You can configure Windows to keep ICS fully enabled by doing the following:

* Hit Start, type "services", and select the Services system app<br/> ![services system app in start](win-services.png)
* In the new window, scroll through the list to find "Internet Connection Sharing (ICS)". Right click it, and select "Properties"<br/>![ics service in listing](win-ics.png)
* In the properties window, there should be a "Startup Type" dropdown. Open this, set it to Automatic, hit Apply, and click OK.<br/>![ics automatic startup settings](ics-config.png)
* Download <a href="https://github.com/Crayphish/vrdocs/raw/refs/heads/main/ics/ics-persist-reboot.zip" download="ics-persist-reboot.zip">this zipped reg file</a>, unzip it, and run it to add a required registry key for ICS to keep running. If this doesn't work or you want to add it manually, check the "Resolution" section on [this page](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/ics-not-work-after-computer-or-service-restart) (Page says Windows 10 but this key is also required for Windows 11)

If you followed the steps correctly, after rebooting your machine, your headset should still be able to connect to your VR Wi-Fi AP or your USB-C ethernet should still work.

*Microsoft regularly changes the behavior of ICS. You may wish to use a script instead to restore ICS after sleep or reboot. If so, you can use DenTech's powershell script [available on the Virtual Desktop discord](https://discord.com/channels/564087419918483486/692030889932095529/1178882282229075978).*

🌏


### Step 4 - Plug in your Router/USB-C Ethernet adapter
ICS should now be consistently active. You can plug in your router or the Ethernet side of your USB-C Ethernet adapter into the PC Ethernet port. The USB side goes to your headset. For USB-C Ethernet users, that should be all you need to do; the connection should come up and the user should be good to run Virtual Desktop for VR with the Wi-Fi interface disabled.

Dedicated router users should also be able to connect their headsets to their router's SSID and have a working VD connection now. In AP mode you can generally use any port on the router, but if you're not sure, pick one of the LAN ports. The remaining step is optional for router users if they want to tweak their Wi-Fi settings.

🌏


### \[Optional\] Step 5 - If you want to tweak your Wi-Fi settings, find your VR router's new IP address

You can open Command Prompt on your machine and use the command "arp -a" to get Windows to list all IP addresses it has seen recently, and look for the "Interface: 192.168.137.1" section:<br/>
![arp command](arp-command.png)
![arp example](arp-example.png)

Make a note of each IP address in the .192.168.137.x range (excluding .1 and .255), and use your internet browser to browse to each address in the arp list until your router's web UI appears:<br/>
 ![address example](address-example.png)

One of these addresses should show your router's web UI and allow you to log in and adjust your Wi-Fi settings for VR. You can check the #start-here channel on the [Virtual Desktop Discord](https://discord.com/invite/rYaXMYsS), or [this guide on reddit](https://www.reddit.com/r/OculusQuest/wiki/faq/virtualdesktop/#wiki_tips_and_tricks) by [u/webheadVR](https://www.reddit.com/user/webheadVR/) which covers the same basic points, which mainly rely on adjusting settings in your dedicated router's web interface.

🌏


## tl;dr - Quick Setup

1. If using a dedicated router, set it into "Access Point Mode"
2. On your PC, enable Internet Connection Sharing on your Internet (usually Wi-Fi) interface, and select your Ethernet interface in the drop down if prompted
3. Set the ICS service to start Automatically and add the registry key that stops it from being disabled silently.
4. Plug your router or USB-C ethernet adapter in
5. *(Optional for Routers)* Use arp -a to find the router's new IP and log into it's interface to tweak your Wi-Fi settings if needed.


## FAQ/Misc

### My HMD "Failed to Obtain IP Address" when connecting to the VR router Wi-Fi

This usually means that ICS is not running, or the router is not properly plugged in from the LAN to the PC ethernet properly. Some routers require specific ports to be used in AP mode; check your router's manual to see which port the manufacturer expects you to use, or follow any instructions about ports mentioned in the Web UI when you change the router into AP mode. 9/10 times any of the LAN ports will work.

If you had your VR setup working, but then the headset started saying this when connecting to Wi-Fi after a reboot/sleep, check Step 5 above for a solution.


### VR Setup Stops Working After Not Being Used for a Short Period

ICS has probably turned itself off. See Optional Step 5 above which will ensure ICS stays enabled, or repeat Step 2 (including unticking the share box and hitting OK) to re-enable ICS.


### It's annoying to have to use arp -a to find the router whenever I want to make changes

You can give your router a static IP address so that it's always reachable from the same address. Usually you would log into the router and put these settings into the LAN settings:

|  | Setting |
| --- | --- |
| **IP** | 192.168.137.2 |
| **Subnet** | 255.255.255.0  (or /24) |
| **Gateway** | 192.168.137.1 |

Here's an example from an ASUS router: ![RT-AX55 LAN settings example](asus-lan.png)

This will ensure the router is always at http://192.168.137.2/. Be aware, if you end up moving the router to a normal setup, that you will have to disable this static setting, since it will no longer automatically get an IP from somewhere else.


### Speedtest in Headset is Worse than Connecting to Main Wi-Fi

This is usually because in ICS, your Windows PC is routing all the internet traffic to your headset and can result in a performance hit to internet traffic. However, VR traffic (directly between PC and HMD) will be as good if not faster. Your Internet speed does not affect your VR performance; it happens all within your network without the internet involved.