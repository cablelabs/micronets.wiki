# The Micronets Gateway

## Abstract/What it does

The Micronets Gateway software is composed of a number of Open Source components which - when installed and configured on a Linux host - can provide both wired and wireless devices with access to the home network and the Internet in a highly controlled and partitioned fashion. 

For example, when the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) creates a Micronet and provisions a device on it using the [Gateway Service API](https://github.com/cablelabs/micronets-gw/tree/master/micronets-gw-service#micronets-dhcp-restcrud-interface), the gateway can install wireless credentials for the device, provide the device its IP address when it joins the network, and ensure the device can only communicate according to the device-level and Micronet-level policy when connected.

For instance, if the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) provisions a device to only communicate with particular Micronets, particular devices, or Internet endpoints/networks - by assigning policy to the Micronet and/or the device - the Gateway will enforce the policy by only allowing packets associated with the permitted Micronets, devices, and Internet hosts to flow through the gateway. 

## How is it instantiated

The [Micronets Gateway Service](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md) and dependent components start when the Gateway boots and run continuously while the gateway is up-and-running. It is associated with a subscriber and maintains a connection with the subscriber's service provider.

## What does it communicate with

The [Micronets Gateway Service](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md) immediately connects to its authenticated peer [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) instance (optionally via the [Micronets Websocket Proxy](https://github.com/cablelabs/micronets/wiki/The-Micronets-websocket-proxy)) when the gateway is started to await commands for managing Micronets and devices. If the Gateway Service isn't able to connect to its peer [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager), and if/when the connection is interrupted, the Gateway Service will continuously attempt to re-establish the connection to try and ensure that the Manager is able to manage the Gateway. When the Micronets Manager can't be reached, the Gateway will operate with the last settings it applied.

The gateway communicates with various services which are installed on the gateway: 

* dnsmasq for DHCP lease management
* OpenVSwitch for packet switching and control
* hostapd for wireless client communication/authentication (with extensions)
* Debian ifupdown hooks to configure the networking components

## What APIs it provides

The Micronets Gateway provide a [REST API](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md#micronets-dhcp-restcrud-interface) that can be invoked directly or via [the REST-over-websocket protocol](https://github.com/cablelabs/micronets-ws-proxy/blob/master/README.md#53-rest-request-definition) defined in the [Micronets Websocket Proxy](https://github.com/cablelabs/micronets/wiki/The-Micronets-websocket-proxy).

Currently the API allows Micronets to be defined (on a subnet basis) and allows devices to be provisioned for particular Micronets. Device- and network-level restrictions (allow/deny rules) can be specified for any device. The DHCP and OpenVSwitch subsystems are configured according to the subnet/Micronet definitions provided in the Micronets Gateway Service API.

## Link(s) to details on how to build

Instructions for running/building the Micronet's Gateway Service and building the installable image from source can be found in [the Micronet's Gateway source repository](https://github.com/cablelabs/micronets-gw).

## Link(s) to details on how to deploy

The Debian installer (and its dependancies) are in the Cablelabs Artifactory.

For Ubuntu 16.04 LTS, the following dependent packages should be installed:

* [libpython3.6-minimal_3.6.5-5~16.04.york1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/libpython3.6-minimal_3.6.5-5~16.04.york1_amd64.deb)
* [libpython3.6-stdlib_3.6.5-5~16.04.york1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/libpython3.6-stdlib_3.6.5-5~16.04.york1_amd64.deb)
* [python3.6-minimal_3.6.5-5~16.04.york1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/python3.6-minimal_3.6.5-5~16.04.york1_amd64.deb)
* [python3.6_3.6.5-5~16.04.york1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/python3.6_3.6.5-5~16.04.york1_amd64.deb)
* [libopenvswitch_2.9.2-1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/libopenvswitch_2.9.2-1_amd64.deb)
* [openvswitch-common_2.9.2-1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/openvswitch-common_2.9.2-1_amd64.deb)
* [openvswitch-switch_2.9.2-1_amd64.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/openvswitch-switch_2.9.2-1_amd64.deb)
* [micronets-hostapd-latest.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/micronets-hostapd-latest.deb)

Note that for Debian releases newer than 16.04, the Python 3.6 packages should not be required.

The Debian package with the Micronets Gateway components can be downloaded from:

* [micronets-gw-current.deb](https://community.cablelabs.com/mvn/micronets-dpkg/pool/micronets-gw-current.deb)

Note that support for installation via an apt repository is in-progress. In the meantime, each of the above packages can be downloaded via curl or wget and installed via dpkg. e.g.

```
wget https://community.cablelabs.com/mvn/micronets-dpkg/pool/micronets-gw-current.deb
dpkg -i micronets-gw-current.deb
```

After installation of the gateway packages, the gateway's `/etc/network/interfaces` file needs to be configured according to the gateway's connectivity and installed network interfaces. An 
[example /etc/network/interfaces file](https://github.com/cablelabs/micronets-gw/blob/master/filesystem/opt/micronets-gw/doc/interfaces.sample) can be found in the Micronet Gateway source repository. 

After the `interfaces` file is configured, the gateway should be rebooted for the changes to take effect.

## Link(s) to API docs

The [Micronet's Gateway Service API](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md#micronets-dhcp-restcrud-interface) is currently documented in the gateway source repository.