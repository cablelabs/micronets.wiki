## Abstract/What it does

The Micronets Gateway 

The Micronets Gateway incorporates a number of components necessary for creating and managing Micronets - and for enforcing the Micronets policy. For example, when the Micronets Manager creates a Micronet and provisions a device on it using the Gateway Service API, the Gateway on-boards the device onto the Micronet-controlled network, assigns the device its address when it joins the network, and ensures the device can only communicate according to the device-level and Micronet-level policy. 

For instance, if the Micronet's Manager provisions a device to only communicate with particular Micronets or hosts on the controlled network or the Internet - by assigning policy to the Micronet and/or the device - the Gateway will enforce the policy by dropping packets to or from Micronets and/or devices via OpenVSwitch. 

## How is it instantiated

The Gateway has a number of components that can be installed on a Debian Linux system using a Debian installer file.

The Micronets Gateway Service and dependent components start when the Gateway boots and immediately connects to its peer Micronets Manager instance via the Micronets Websocket Proxy. If the Gateway Service isn't able to connect to its peer Micronets Manager, and if/when the connection is interrupted, the Gateway Service will continuously attempt to re-establish the connection to ensure that the Manager is able to manage the Gateway. 

The gateway currently utilizes dnsmasq for DHCP lease management, openvswitch for packet switching and control, hostapd for wireless client communication/authentication, and ifupdown hooks to configure openvswitch.

## What else does it communicate with

The Micronets Gateway is controlled via Micronets Manager and interacts with OpenVSwitch and the Linux networking facilities to setup and maintain the Micronets, a DNS server (DnsMasq) to setup device-to-address mappings and receive lease notifications, and uses the Micronets Websocket Proxy to maintain a control connection with the Micronets Manager.

## What APIs it provides

The Micronets Manager provides REST APIs that can be invoked directly or via the REST-over-websocket protocol defined in the Micronets Websocket Proxy.

Currently the API allows subnets/Micronets to be defined and allows devices to be added to the subnets. Device- and network-level restrictions (allow/deny rules) can be specified for any device. The DHCP and OpenVSwitch subsystems are configured according to the subnet/Micronet definitions provided in the Micronets Gateway Service API.

## Link(s) to details on how to build

Instructions for running/building the Micronet's Gateway Service and building the installable image from source can be found in the Micronet's Gateway source repository.

## Link(s) to details on how to deploy

Instructions on installing the Micronet Gateway components - including installation of the Micronets Gateway Debian package, installation of package dependencies, and configuration of the /etc/network/interfaces file - can be found in the Micronet's Gateway source repository.

## Link(s) to API docs

The Micronet's Gateway API is currently documented in the source repository. Swagger documentation is forthcoming.
