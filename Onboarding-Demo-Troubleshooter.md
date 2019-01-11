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

## Gateway

### Micronets Gateway Service

* Make sure the interface configurations are correct in /etc/network/interfaces

* Ensure the gateway service is configured to connect to the correct websocket destination/proxy and that it has a unique path. These are set via the WEBSOCKET_SERVER_ADDRESS/WEBSOCKET_SERVER_PORT and WEBSOCKET_SERVER_PATH. For example, in the BaseConfig section of config.py:

```
   WEBSOCKET_SERVER_ADDRESS = "ws-proxy-api.micronets.in"
   WEBSOCKET_SERVER_PORT = 5050
   WEBSOCKET_SERVER_PATH = '/micronets/v1/ws-proxy/my-gateway-name'
```

Note the Micronets Gateway Service should be running the DnsmasqTestingConfig or DnsmasqProductionConfig - which use variables from the BaseConfig.

* Ensure that the Micronets Manager is connecting to or hosting the same websocket. And ensure it's associated the gateway with a "switch config" block that corresponds to the gateway. (TODO: Link to an example)

Note: This is temporary until [Micronets gateway task #25](https://github.com/cablelabs/micronets-gw/issues/25) is complete

* Check the status of the micronets gateway service:
 
```
   sudo systemctl status micronets-gw.service
```

* Ensure that the gateway service is able to connect to its websocket control connection. Look for an entry like the following in the /opt/micronets-gw/micronets-gw.log file:

```
   micronets-gw-service: INFO WSConnector: init_connect opened wss://ws-proxy-api.micronets.in:5050/micronets/v1/ws-proxy/my-micronets-gateway.
```

Note that there may be more than one of these entries in the log file if/when the control connection is interrupted/restarted.

* If connecting via a proxy, ensure that the peer is connected. Look for an entry like the following in the /opt/micronets-gw/micronets-gw.log file:

```
   WSConnector: HELLO handshake complete.
```

* Some subnet/device definitions require DNS names to be resolved - and will return the caller of the REST API an error if they cannot be resolved. Look for entries like this in /opt/micronets-gw/micronets-gw.log:

```
   Returning status 400 for POST request for /micronets/v1/dhcp/subnets/WiredSubnet-001/devices:
   Supplied hostname 'www.blah.com' in field 'allowHosts' of 
   '{'deviceId': 'MyWiredDevice01', 'macAddress': {'eui48': 'b8:27:eb:75:a4:8a'}, 'networkAddress': {'ipv4': '192.168.250.11'}, 'allowHosts': ['www.blah.com']}' 
   is not valid: [Errno -2] Name or service not known
```

The fix for this is to ensure that DNS resolves are setup (either via DHCP or /etc/network/interfaces) or by adding an entry or entries to /etc/hosts.

### Micronets DHCP Troubleshooting

* TBD

### HostAP Troubleshooting

* TBD

