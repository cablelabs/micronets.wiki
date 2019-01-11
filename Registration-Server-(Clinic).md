## Abstract
This is a public facing server prototype that could be used by medical facilities (e.g. clinics) to effect the frictionless onboarding of a medical device to an MSO subscriber's account. Specifically, it facilitates the installation of the credentials required to connect the device to the subscriber's WiFi network.

## Developers
The repository for the Registration Server is [micronets-reg-server](https://github.com/cablelabs/micronets-reg-server)

## Overview
The Registration Server provides a web portal for clinic staff to manage the device onboarding process. It also provides an API for a medical device to initiate the onboard sequence, advertise itself as an available device on the web portal, submit a CSR and finally install the obtained certificate. 

## Operation
### Preliminary Setup
The initial state of a device is that it is provisioned onto the clinic wifi, and does not yet have any subscriber network certificates or credentials. As part of the clinic provisioning, it has the URL of the registration server baked in.