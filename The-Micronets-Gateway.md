# The Micronets Gateway

## Abstract/What it does

The Micronets Gateway incorporates a number of components necessary for creating and managing Micronets on the gateway - and for enforcing the Micronets policy. For example, when the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) creates a Micronet and provisions a device on it using the [Gateway Service API](https://github.com/cablelabs/micronets-gw/tree/master/micronets-gw-service#micronets-dhcp-restcrud-interface), the gateway on-boards the device onto the wireless network, provides the device its IP address when it joins the network, and ensures the device can only communicate according to the device-level and Micronet-level policy. 

For instance, if the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) provisions a device to only communicate with particular Micronets, particular devices, or Internet endpoints/networks - by assigning policy to the Micronet and/or the device - the Gateway will enforce the policy by only allowing packets associated with the permitted Micronets, devices, and Internet hosts to flow through OpenVSwitch. 

## How is it instantiated

The Gateway has a number of components that are installed on a Debian Linux system using an installer provided with the Micronets Gateway distribution. 

The [Micronets Gateway Service](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md) and dependent components start when the Gateway boots and immediately connects to its peer [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) instance via the [Micronets Websocket Proxy](https://github.com/cablelabs/micronets/wiki/The-Micronets-websocket-proxy). If the Gateway Service isn't able to connect to its peer [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager), and if/when the connection is interrupted, the Gateway Service will continuously attempt to re-establish the connection to try and ensure that the Manager is able to manage the Gateway. When the Micronets Manager can't be reached, the Gateway will operate with the last settings it applied.

The gateway currently utilizes dnsmasq for DHCP lease management, openvswitch for packet switching and control, hostapd for wireless client communication/authentication, and ifupdown hooks to configure openvswitch.

## What else does it communicate with

The Micronets Gateway is controlled via [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-Manager) and interacts with OpenVSwitch and the Linux networking facilities to setup and maintain the Micronets, a DHCP server (DnsMasq) to setup device-to-address mappings and receive lease notifications, and uses the [Micronets Websocket Proxy](https://github.com/cablelabs/micronets/wiki/The-Micronets-websocket-proxy) to maintain a control connection with the Micronets Manager and perform asynchronous notifications.

## What APIs it provides

The Micronets Gateway provide a [REST API](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md#micronets-dhcp-restcrud-interface) that can be invoked directly or via [the REST-over-websocket protocol](https://github.com/cablelabs/micronets-ws-proxy/blob/master/README.md#53-rest-request-definition) defined in the [Micronets Websocket Proxy](https://github.com/cablelabs/micronets/wiki/The-Micronets-websocket-proxy).

Currently the API allows subnets/Micronets to be defined and allows devices to be added to the subnets. Device- and network-level restrictions (allow/deny rules) can be specified for any device. The DHCP and OpenVSwitch subsystems are configured according to the subnet/Micronet definitions provided in the Micronets Gateway Service API.

## Link(s) to details on how to build

Instructions for running/building the Micronet's Gateway Service and building the installable image from source can be found in [the Micronet's Gateway source repository](https://github.com/cablelabs/micronets-gw).

## Link(s) to details on how to deploy

Instructions on installing the Micronet Gateway components - including [installation of the Micronets Gateway Debian package](https://github.com/cablelabs/micronets-gw/blob/master/README.md#installing-the-debian-package-for-the-micronets-gateway), [installation of package dependencies](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md#dependencies), and configuration of [the /etc/network/interfaces file](https://github.com/cablelabs/micronets-gw/blob/master/filesystem/opt/micronets-gw/doc/interfaces.sample) - can be found in the Micronet Gateway source repository.

## Link(s) to API docs

The [Micronet's Gateway Service API](https://github.com/cablelabs/micronets-gw/blob/master/micronets-gw-service/README.md#micronets-dhcp-restcrud-interface) is currently documented in the gateway source repository.