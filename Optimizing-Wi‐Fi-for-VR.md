### [Page is Incomplete] ###

Wi-Fi is better suited to transmitting data 'eventually'. While you can transmit a lot of data at a decent rate, many of Wi-Fi's modern features are about range and managing multiple devices at once. All of these modern features come at costs, like slight hiccups in latency when channels or bands change, mesh nodes hand off to another node, etc. These hiccups are small enough that you don't notice them when browsing social media or streaming video with a buffer.

VR needs low latency and high bandwidth, which is a fringe case most Wi-Fi networks aren't equipped to deal with. Since player input is real time from their movements, the buffer is very tight, so latency must be low, and for video on a screen directly in front of your face, the bitrate must be high in order to get good quality. This means VR is a bit of a 'nightmare scenario' for Wi-Fi, but it can be done with a few tweaks to a decent router. Note that some of these tweaks are not great for other devices that might benefit from the features you are disabling, such as band steering. If your Wi-Fi network is already in regular use by a lot of devices, you may need to consider a separate, dedicated router that you can adjust for VR streaming.

Below are the basic steps you can take to optimize your Wi-Fi router for VR, and should lead to a decent streaming VR experience as long as your router is capable and location permits:


## Wire your PC to your router via Ethernet ##
![ethernet](https://github.com/user-attachments/assets/c7db37f2-0ce6-4d8b-813a-064db0b842cc)

This is by far the number one most important thing for good VR performance. Wi-Fi doesn't work point-to-point; your headset and PC do not talk directly to each other when they are on the same Wi-Fi. Instead, they send and receive all traffic through your Wi-Fi Router or Access Point. VR traffic has to be sent from your PC over the radio to your Wi-Fi router, which then needs to send it back over radio to the VR headset. You are doubling up on bad signal and interference and overloading the router when you use **both** your PC _and_ headset on Wi-Fi. Don't do this; all VR streaming apps recommend Ethernet for a reason.

Note: You don't need to use your internet router for streaming VR, you can get a separate router, plug that into your PC with ethernet and connect your headset to _that_ in order to get a good VR experience. The PC can continue to get internet via Wi-Fi from your internet router.


## Use your VR headset close to your Wi-Fi Router, ideally with 'line of sight' (no obstacles between your headset and the router) ##
![distance-obstacles](https://github.com/user-attachments/assets/6ab82ebe-e482-420d-a78c-bce39218da10)

High speed Wi-Fi drops off quickly with distance, or when trying to pass through objects, especially metal or greenery. You give your VR headset the best possible chance of receiving a clear full-speed signal by being close to the router with no obstacles in between you and it.


## Separate your Wi-Fi router's SSIDs - Disable Band Steering/Smart Connect ##
![band-steering](https://github.com/user-attachments/assets/8a737f10-048b-41d6-9b6f-34195dd45ec0)


Modern Wi-Fi routers will usually come with a feature where all of it's "bands" are combined into one SSID, but the router manages which band your device is on based on distance and signal. This is fine for Youtube and Twitter, but you don't want your VR headset to switch between 5ghz and 2.4ghz, as 2.4ghz is almost always too slow for VR. You need to change your router's settings to separate these bands into separate SSIDs so you can pick the 5ghz or 6ghz one yourself and only connect to that band.  This feature is called "Band Steering", sometimes "Smart Connect", and needs to be turned off. When off, your router's Wi-Fi configuration page should allow you to set separate names and passwords for each band, and your devices will see each band as a separate Wi-Fi network to connect to.

