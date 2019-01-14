## Abstract
The IdOra Server serves as a custodian of access tokens (credentials) on behalf of a subscriber. The subscriber can authorize IdOra to obtain, store, and present these access tokens to pre-authorized third party services, usually for the purpose of logging the subscriber into a web page by scanning a QRCode or some other non user/password method.

## Origins
The IdOra project was originally developed by Bob Lund (CableLabs). This implementation is a derivation of the original codebase, with minor changes required to integrate it into the Micronets ecosystem.

## Developers
The repository for the Registration Server is [micronets-idora-server](https://github.com/cablelabs/micronets-idora-server)

## Overview
The Idora Server provides a web portal for the subscriber to select and authorize access to third party services. This is done using standard OAUTH2 api requests to request and subsequently store the subscriber's access tokens. It also provides an API to present access tokens to pre-authorized services on behalf of the subscriber.

## Operation
### Website (service) Setup
The subscriber navigates to the IdOra portal at `https://mycable.co/idora`. Login and then click the Websites tab to set up an authorized service. You will be redirected (OAUTH2) to the service login screen. If you accept, an access token will be 
The patient/subscriber is at the clinic with their mobile device, which has an MSO provided app installed that facilitates web page logins via scanning a QRCode.

### Remote Login
The subscriber navigates to the login screen for a service that has been previously authorized (see above). When the QRCode appears, the subscriber scans it with the MSO provided mobile app. (The subscriber has already logged in to the IdOra account from the mobile app). The metadata (serviceID, sessionID) from the QRCode is sent to the IdOra Server along with the subscriber's ID. If IdOra has an access token for that subscriber/service, a remote login request is sent to the service and the subscriber is automatically logged in.

NOTE: IdOra is not necessarily a component of the MSO. It could easily operate independently to provide this functionality for services not owned by the MSO. For this reason, at least for now, the IdOra account and the MSO account ARE NOT THE SAME ACCOUNT. Credentials must be set up separately.

## Installation
Detailed instructions for building and installing the IdOra Server can be found [here](https://github.com/cablelabs/micronets-idora-server)