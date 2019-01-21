## Abstract/What it does

The Micronets Gateway 

The Micronets Gateway incorporates a number of components necessary for creating and managing Micronets - and for enforcing the Micronets policy. For example, when the Micronets Manager creates a Micronet and provisions a device on it using the Gateway Service API, the Gateway on-boards the device onto the Micronet-controlled network, assigns the device its address when it joins the network, and ensures the device can only communicate according to the device-level and Micronet-level policy. 

For instance, if the Micronet's Manager provisions a device to only communicate with particular Micronets or hosts on the controlled network or the Internet - by assigning policy to the Micronet and/or the device - the Gateway will enforce the policy by dropping packets to or from Micronets and/or devices via OpenVSwitch. 

## How is it instantiated

The Gateway has a number of components that can be installed on a Debian Linux system using a Debian installer file.

The Micronets Gateway Service and dependent components start when the Gateway boots and immediately connects to its peer Micronets Manager instance via the Micronets Websocket Proxy. If the Gateway Service isn't able to connect to its peer Micronets Manager, and if/when the connection is interrupted, the Gateway Service will continuously attempt to re-establish the connection to ensure that the Manager is able to manage the Gateway. 

## What else does it communicate with

## What APIs it provides

## Link(s) to details on how to build

## Link(s) to details on how to deploy

## Link(s) to API docs
