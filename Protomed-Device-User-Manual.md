
## Abstract
Protomed is a faux medical device that can be used to demonstrate the onboarding process for a medical device.
It consists of a Raspberry Pi Zero W, an OLED display, a Powerboost 500 charge unit, a 3.7v battery, and a variety of switches and discrete electronic components.

![](https://github.com/cablelabs/micronets-pi/blob/master/device/pictures/ProtomedOperation.png)
## Developers
The repository for the Protomed device is [micronets-pi](https://github.com/cablelabs/micronets-pi). In addition to the source code, it includes device construction details, a bill of materials and 3D printable STL files for the plastic case.

## Messaging
The Protomed Device communicates with the following Micronets components:
* [Registration Server](https://github.com/cablelabs/micronets-reg-server)
    + `OUT` Advertise Device
    + `OUT` Request CSR Template
    + `OUT` Request WiFi Credentials (Certificate + Metadata)

## Storage
The following data specific to micronets is stored on the device:
* wpa_supplicant.conf (prioritized list of SSIDs and configuration)
* public/private key pair
* certificate (if onboarded) for subscriber wifi network

## Operation

### Battery
The battery should be fully charged before use. Plug the USB cable into the Charge Port. The Charge Indicator will be yellow while charging and green when fully charged. 

Note: The indicator will remain green only when the device is powered down - a yellow indicator means only that the battery is less than 100%. 

Important: When the charge cable is plugged in, the device does NOT use power from the charge cable, only the battery is used. Therefore, a fully discharged battery will probably not operate the device until sufficient charge has been achieved.

A fully charged battery will last approximately 1 hour.

Do not leave the charge cable plugged in at all times. This will eventually cause the battery to swell. When not using the device, it is recommended to do a shutdown (press and hold the RED button), switch off power (red button on the side) and then disconnect the cable.
 
When the battery is critically low, the red Low Battery LED will illuminate and the screen will display Low Battery. The device will power down in 60 seconds to prevent damage to the SD card.

![picture](https://github.com/cablelabs/micronets-pi/blob/master/device/pictures/LowBattery.png)

### Power Up
- Set On/Off switch to the ON (up) position
- Press Power Up/Down button
- Wait for device to boot and display to initialize (will take a minute or two)
### Onboard
- Open a browser window to `https://demo.alpineseniorcare.com/micronets2/portal/device-list`
  - Note: To use a different URL for the registration server, SSH to device and change `/etc/micronets/config/thisRegistration.json`
- Press Onboard button on the ProtoMed device
- Device appears in browser window
- Click on device to select it
- A window appears to select the subscriber's Network Provider (MSO)
- Browser window is redirected to the MSO for authorization to onboard device
- Either click the QRCode or scan the QRCode with iPhone running the iOS scanner app
- Progress window appears as device is onboarded
- ProtoMed device shows progress messages on the OLED display
- Onboard completes and the Provision icon is displayed in the header field
### Restore Defaults
This removes all subscriber WiFi network credentials and restores default (clinic) WiFi network credentials
- Use a paper clip to press the restore button on the front of the device
### Power Down
- Press and hold the Power Up/Down button for 5 seconds until the shutdown message appears on the screen
- Device powers off
- Set On/Off switch to the OFF (down) position (optional)
### Restart Software w/out rebooting device (much quicker)
- Momentarily press the Power Up/Down Switch. You should see restart messages displayed on the screen.
- This also cycles the wifi off/on so as to make the device walk the SSID priority list again.

## Controls

#### On/Off Switch
When in the OFF (down) position, the battery is disconnected from the circuit. This is useful for preventing accidental power-up of the device and for forcing a power off of the device when necessary. (Use sparingly)

#### Mode Switch
This is a software defineable switch. Currently, when in the ON (up) position, the device uses DPP for onboarding (displays a QRCode when the onboard button is pressed). Default is OFF (down), which causes the device to use the normal clinic onboarding sequence described earlier.

#### Restore Switch
This is a recessed momentary switch (use a paper clip to press). When pressed, the subscriber WiFi credentials are removed and the `wpa_supplicant.conf` file is reconstructed to contain only the default SSID (clinic) and an additional mobile Hot Spot SSID. More SSIDs can be added to this restored configuration by modifying `wpa_reset()` and adding additional configuration files to the `networks` folder. 

#### Power Up/Down Switch
This is a soft latching circuit for initiating the power-on (boot) sequence, application restart, and the power-off (shutdown) sequence.

#### Onboard Switch
Press once to initiate the Onboard Sequence (either DPP mode or Clinic mode) or to cancel an Onboard Sequence in progress.

#### Restart Application
To restart the `protomed.py` service, momentarily press the Power Up/Down Switch. You should see "Restarting.." displayed on the screen. The wifi will be cycled (off/on) and then the application will restart.

#### SSH Access
To make changes to the configuration or download new software, SSH credentials are `micronets-dev:858CoalCreek`

## Indicators
### OLED Display
#### Banner
A blue header that displays "Micronets" or "Micronets DPP". When the device has been provisioned with credentials for the subscriber's WiFi network, the Provisioned icon is also displayed.

#### Status
A green footer that displays the WiFi connection status. This consists of alternating fields of SSID and IP Address and a WiFi icon. If there is no connection, SSID will be blank, IP Address will display "NO IP ADDRESS" and the WiFi icon is not displayed. Note: If there is an issue with DHCP, you may see the SSID and WiFi icon displayed, but instead of the IP Address, you will see "NO IP ADDRESS".

#### Log Messages
Progress and Error Messages are displayed in the black area between the Banner and Status areas. After 30 seconds of inactivity, the message area is cleared.

#### Screen Saver
After 1 minute of inactivity, the screensaver will activate. Pressing either the GREEN or RED button will exit the screensaver.

### LED Indicators
#### Power Indicator
A red LED indicating that power has been applied to the Raspberry Pi.

#### Activity Indicator
A green LED indicator with the following states:

- OFF : The device has not been provisioned 
- ON : The device has been provisioned
- Blinking : Onboarding (provisioning) in progress

*NOTE: At this time, the device labeled "ProtoMed 1" has an inoperative Activity Indicator. This may be due to a bad GPIO port on the Raspberry Pi. However, the same information can be gleaned from the Provisioned Icon and the onscreen messages*

# Construction
## Case
The case is comprised of two 3D printed shell halves (lid and base). There is also a small switch block to extend the On/Off switch to the surface of the case.

The case was designed using Autodesk Fusion 360 (Mac/PC). 

### Model
#### Design Files
`model/ProtoMed Gen 2.f3d`

`model/Switch Block.f3d`

#### STL Files
`model/ProtoMed Lid.stl`

`model/ProtoMed Base.stl`

`model/Switch Block.stl`

## Electronics
The device electronics are constructed using a prototype pcb with 2.54mm hole spacing, soldered on headers and wire wrapping as interconnects. It would be much easier to open an existing device and construct by example rather than describe each feature. The device could also be constructed simply by following the schematic diagram and using components and layout as desired. 

![picture](https://github.com/cablelabs/micronets-pi/blob/master/device/pictures/ProtomedSchematic.png)

### Components

- Pi Zero W
- PowerBoost 500 (Adafruit)
- Lithium Ion 3.7v 350 mAh
- OLED SSD1351 Display
- Red 3mm LED
- Green 3mm LED
- (2) Momentary switches w/color caps (Power Up/Down & Onboard)
- (1) Momentary switch (Restore)
- (2) DPDT switch (On/Off & Mode)
- Resistor R1: 22K
- Resistor R2: 100K
- Resistor R3: 220K (100K-220K, varies EN hold time on power-up)
- Resistor R4: 4.7K (adjust for the specific LED)
- Resistor R5: 4.7K (adjust for the specific LED)
- Resistor R6: 10K
- Resistor R7: 10K
- Resistor R8: 10K
- Resistor R9: 10K
- Capacitor C1: 100uf
- Diode D1: 1N4001
- 2.54 single row headers (for wirewrapping)
- 2.54 double row right angle header (for P2 PCB interconnect)

