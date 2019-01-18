## Abstract/What it does

The Micronets Websocket Proxy allows peers to establish a secure websocket channel by connecting to a common URI on the Proxy. This allows two peers to connect and communicate without exposing any interfaces or ports.

Proxy clients are authenticated using X.509 client certificates provided in the secure websocket TLS exchange.

## How is it instantiated

The Proxy source includes support for [instantiation via systemd on Linux](https://github.com/cablelabs/micronets-ws-proxy#15-running-the-websocket-proxy-using-systemd) or [as a Docker container](https://github.com/cablelabs/micronets-ws-proxy#16-running-the-websocket-proxy-using-docker).

## What else does it communicate with

Currently the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-manager) and its peer [Micronets Gateway](https://github.com/cablelabs/micronets/wiki/Micronets-gateway) establish their communication channel by connecting to a common URI on the Websocket Proxy. e.g. They both establish a secure websocket connection using subscriber and box ID, such as "wss://websocket-proxy-address:port/micronets/v1/ws-proxy/sub/8675309/00224dd149bb".

## What API's it provides

The Websocket Proxy uses the standard TLS and websocket protocol messaging to establish the connection. [A simple protocol is defined by the Proxy](https://github.com/cablelabs/micronets-ws-proxy#5-websocket-message-format) [for performing the peer handshake](https://github.com/cablelabs/micronets-ws-proxy#52-hello-message-definition), [invoking REST APIs on the peers](https://github.com/cablelabs/micronets-ws-proxy#53-rest-request-definition), and [performing asynchronous notifications](https://github.com/cablelabs/micronets-ws-proxy#55-event-message-definition).

## Link(s) to details on how to build

[Instructions for building and running the Websocket Proxy](https://github.com/cablelabs/micronets-ws-proxy#1-quick-start) can be found in the Micronets Websocket Proxy README

## Link(s) to details on how to deploy

Instructions for deploying the Websocket Proxy [via Linux systemd](https://github.com/cablelabs/micronets-ws-proxy#15-running-the-websocket-proxy-using-systemd) and [via a Docker container](https://github.com/cablelabs/micronets-ws-proxy#16-running-the-websocket-proxy-using-docker) can be found in the Micronets Websocket Proxy README.

Instructions for [generating the Proxy's server cert](https://github.com/cablelabs/micronets-ws-proxy#2-setting-up-proxy-authorization-using-certificates) and [generating the peer client certs](https://github.com/cablelabs/micronets-ws-proxy#23-generating-the-cert-to-be-used-for-the-micronets-manager) are also contained in the Proxy README.

## Link(s) to API docs

The [Websocket Proxy protocol](https://github.com/cablelabs/micronets-ws-proxy#5-websocket-message-format) is documented in the Micronets Websocket Proxy README