## Abstract
The MSO Portal (Stub) is a placeholder for MSO Portal, used to test the front end components without a functioning backend present.

## Developers
The repository for the Authorization Server is [micronets-mso-portal-stub](https://github.com/cablelabs/micronets-mso-portal-stub)

## Overview
The MSO Portal (Stub) has a subset of the MSO Portal exposed API methods, specifically as pertains to the Authorization Server and the Registration Server.

## Messaging
The MSO Portal (Stub) communicates with the following Micronets components:
* [Registration Server](https://github.com/cablelabs/micronets-reg-server)
    + `IN` CSR Template Requests on behalf of medical device
    + `IN` Certificate Requests on behalf of medical device
* [Authorization Server](https://github.com/cablelabs/micronets-auth-server)
    + `IN` Request registration token
    + `IN` Request subscriber metadata

Detailed descriptions of the APIs for this server can be found [here](https://github.com/cablelabs/micronets-mso-portal-stub#API)

## Operation
### Required components
In addition to MSO Portal Stub, the following components are required to complete the front end test system:
* micronets-reg-server
* micronets-auth-server
* micronets-idora-server (optional, can just click on the QRCode instead of scanning it)
* micronets-idora-client (optional, can just click on the QRCode instead of scanning it)
* Protomed Device (optional, can just run the following script: `micronets-reg-server/test/scripts/onboardDevice.sh)

Additional information about the Protomed Device can be found [here](https://github.com/cablelabs/micronets/wiki/Protomed-Device-User-Manual)
## Installation
Detailed instructions for building and installing the MSO Portal (Stub) can be found [here](https://github.com/cablelabs/micronets-mso-portal-stub#Build)