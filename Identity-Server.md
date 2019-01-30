# Identity Server

## Abstract/What it does
Identity Server is designed to create device specific x.509 certificates using a subscriber root certificate.

## How is it instantiated
The Identity Server can be run manually [via npm commands](https://github.com/cablelabs/identity-service/blob/master/README.md#11-running-the-identity-server-manually) or [as a Docker container](https://github.com/cablelabs/identity-service/blob/master/README.md#12-running-the-identity-server-using-docker).


## What else does it communicate with

The Identity Server communicates with the following Micronets components:

### Micronets Manager
       * IN CSR Template Requests on behalf of medical device
       * IN Certificate Requests on behalf of medical device


## Link(s) to details on how to build
Instructions for building and running the Identity Server API [can be found in the Identity Server API README](https://github.com/cablelabs/identity-service/blob/master/README.md#11-running-the-identity-server-manually)

## Link(s) to details on how to deploy
Instructions for running the Identity Server API [can be found in the Identity Server API README](https://github.com/cablelabs/identity-service/blob/master/README.md#12-running-the-identity-server-using-docker)



