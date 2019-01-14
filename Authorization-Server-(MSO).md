## Abstract
The Authorization Server is an OAUTH compliant server that is part of the MSO infrastructure. It is used for authentication and authorization functions, the latter implemented as an OAUTH API for granting access tokens.

## Origins
The Authorization Server was initially part of IdOra, a project that was originally developed by Bob Lund (CableLabs). This implementation is a derivation of the original codebase, with minor changes required to integrate it into the Micronets ecosystem.

## Developers
The repository for the Authorization Server is [micronets-auth-server](https://github.com/cablelabs/micronets-auth-server)

## Overview
The Authorization Server provides authentication for subscriber logins and for the generation of OAUTH access tokens to be used at a later time for remote logins (by scanning a QRCode instead of providing username/password)

## Operation
### Website (service) Setup
The subscriber navigates to the IdOra portal at `https://mycable.co/idora`. The subscriber logs in and then clicks the Websites tab to set up an authorized service. The subscriber will be redirected (OAUTH2) to this server's login screen. If the subscriber accepts the described action, an access token will be generated and returned to the Idora portal. More information [here]()https://github.com/cablelabs/micronets/wiki/Idora-Server-(credential-server)

### Remote Login
The subscriber navigates to the login screen for a service that has been previously authorized (see above). When the QRCode appears, the subscriber scans it with the MSO provided mobile app. (The subscriber has already logged in to the IdOra account from the mobile app). The metadata (serviceID, sessionID) from the QRCode is sent to the IdOra Server along with the subscriber's ID. If IdOra has an access token for that subscriber/service, a remote login request is sent to this server and the subscriber is automatically logged in.

## Installation
Detailed instructions for building and installing the Authorization Server can be found [here](https://github.com/cablelabs/micronets-auth-server)