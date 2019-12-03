This preliminary document describes the new screens and behavior for "Demo Mode" on the Raspberry Pi STA (IoT) device. (Comcast specific UI)

## Enabling Demo Mode
The following default settings in `/etc/micronets/config/config.json` are used to control demo mode.
```
  "demo": true,
  "splashAnimationSeconds": 10,
  "onboardAnimationSeconds": 5,
  "comcast": true
```

## Startup Sequence

When rebooting the Pi or restarting the python application, an  application splash animation appears for a maximum of 10 seconds (configurable). The reasons for the splash screen are twofold:
  - If an ethernet cable is connected, the IP address of that network adaptor is displayed in the footer. This is to make it easy for developers to ssh into the device.
  - If the Pi has been provisioned onto a wifi network, this gives the Pi time to connect.

If the Pi connects to a pre-provisioned SSID during startup, the splash animation will terminate immediately after the connection is established - unless there is an ethernet cable connected, in which case the splash will remain until a total of 5 seconds has elapsed, such that the ethernet IP address can be observed.

**Note:** You can cancel the splash animation at any time by tapping on the animation or using any of the 4 function buttons:
 - onboard
 - cycle wifi
 - settings
 - power/restart
<br/><br/><br/>

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-splash1.jpg)

**Figure 1:** Splash Animation without ethernet
<br/><br/><br/>

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-splash2.jpg)

**Figure 2:** Splash Animation with ethernet
<br/><br/><br/>

## Status Screen
At the end of the splash animation and at the end of an onboard operation, the display will reflect one of two states:
- The wifi adaptor is not connected. This can be due to one of the following conditions:
  + The adapter is not provisioned, i.e. has not received credentials via DPP
  + The adapter has been provisioned, but was not able to associate with the SSID
  + The adapter has associated with the SSID, but was unable to obtain an IP address via DHCP
- The wifi adaptor has associated with the SSID and has acquired an IP address

<br/><br/><br/>

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-status1.jpg)

**Figure 3:** Status Screen - Not Connected
<br/><br/><br/>

If the `Not Connected` screen is displayed (Figure 3), you can tap on the screen to toggle the message window, which will give detailed information about the failure:

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-status1a.jpg)

**Figure 4:** Message Window - Successfully connected
<br/><br/><br/>



![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-status4.jpg)

**Figure 5:** Status Screen - Successfully connected
<br/><br/><br/>

**Note:** The psk/password is truncated if over 16 characters and ellipses are added:

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-status4a.jpg)

**Figure 6:** Status Screen - Successfully connected (long psk/password)
<br/><br/><br/>


## Onboard Sequence
Clicking the PLUS icon begins the onboarding sequence. A QR Code is displayed on the screen. Once the QR Code is scanned using the mobile configurator UI (Or tapped as a bypass operation), the DPP negotiation begins.

**Note:** The onboard sequence can be canceled by tapping the countdown field

#### If the DPP onboarding is successful:
 - the countdown is canceled immediately
 - the QR Code is erased
 - a fireworks animation appears for 5 seconds
 - the status screen appears with a success status: (Figure 5).

#### If the DPP onboarding fails:
 - the countdown reaches zero
 - the QR Code is erased
 - the status screen appears with a failed status: (Figure 3)
<br/><br/><br/>

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/qrcode.jpg)

**Figure 6:** Onboard Screen - QR Code displayed
<br/><br/><br/>

![](https://github.com/cablelabs/micronets-pi/blob/cablelabs/sjohnson/comcast-demo/device-gen2/images/cc-fireworks.jpg)

**Figure 7:** Onboard Success - Fireworks animation displayed
<br/><br/><br/>

**Note:** You can cancel the onboard animation at any time by tapping on the animation or using any of the 4 function buttons:
   - onboard
   - cycle wifi
   - settings
   - power/restart
