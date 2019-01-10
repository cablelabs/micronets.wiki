Things to check when the demo doesn't work. This is broken into two sections - the front end user experience and the back end network provisioning.

# Front End (clinic browser)
Here for things related to getting the certificates installed on the device (was the device able to receive and install the certificate?)

## All Machines (VMs)

* `/etc/hosts` file if not using DNS
* `/etc/micronets/docker-update` script
    * Ensure URLS and ports are correct
* `/etc/nginx/sites-enabled/*`
    * Check virtual host files for correct proxy-pass entries

## ProtoMed Device

* Check red power switch on side of device and power on with red button.
* Ensure `visitors` or `micronets-hs` SSID is available and device is connected to WiFi
* ssh in `micronets-dev:858CoalCreek`
    * Check `/etc/micronets/config/thisRegistration.json`. 
    * Check that URL has matching host entry in `/etc/hosts` if not using DNS
* To change device profile, create a symlink from `/etc/micronets/config/thisDevice` to one of the profiles in `/etc/micronets/config/devices`
* Ensure mode switch (on side) is correct for clinic or DPP
* To restart the app, click RED button
* To shutdown, hold RED button
* For more debug information, check reg-server logs
* For more information about the device, see the [Protomed User Manual](https://github.com/cablelabs/micronets/wiki/Protomed-Device-User-Manual)

## QRCode Scanner (iPhone)
* iOS PIN 1 2 4 8 1 6
* App == IdOra
* To change the IdOra Server URL (for Logins), use the Settings menu (upper right corner)
* Login account is `grandma:grandma`
* To permanently change the default IdOra Server URL, edit `www/index.html` in the `micronets-idora-client` repo and rebuild the application. The instructions are in the README file. You'll need an iOS developer account and you'll need to attempt a build (cordova run) and then open the xcode project, set your developer ID, then build again.
* You may be prompted to allow app from untrusted developer (me!). You'll have to allow this in Settings

## Registration Server

* Check the MSO list `/etc/micronets/config/reg-server.conf` for correct URLS (used for the MSO dropdown menu). You need both `auth-server` and `mso-portal` URLS. NOTE: This file is on the VM itself, as the config folder is mounted by the docker container.
* For the clinic webapp, make sure you are using the correct proxy location, eg. `/micronets` in your browser URL
* Make sure you have popups enabled (popup checker should tell you)
* Make sure ProtoMed device has correct reg-server URL (see above)
* If you are getting errors in the popup when you select the MSO, see Authorization Server section

## Authorization Server

* If you are getting a 500 error, the MSO portal and/or MongoDB is probably not up. Also check docker-update script for correct URLS
* if you are getting a 502 error, problem is probably related to the API between the MSO Portal and the Identity Server
* If the onboarding hangs, it is probably not receiving the CSR Template or CERT from the Identity Server

## Example host file if not using DNS (clinic VM)
```
127.0.0.1	localhost
127.0.1.1	nccoe-clinic

10.36.32.51	nccoe-clinic nccoe-clinic.micronets.in nccoe.alpineseniorcare.com
10.36.32.134	nccoe-mso nccoe-mso.micronets.in nccoe.mycable.co
10.36.32.133	nccoe-mm nccoe-mm.micronets.in

10.36.32.133	nccoe-mm-api nccoe-mm-api.micronets.in
10.36.32.133	nccoe-ca nccoe-ca.micronets.in
10.36.32.134	nccoe-mud.micronets.in nccoe-mso-api.micronets.in

```

# Backend
Here for things related to the provisioning of subnets (is device able to connect to the new SSID?)