## Abstract/What it does

The Micronets Websocket Proxy allows peers to establish a secure end-to-end websocket channel by connecting to a common URI on the Proxy. This allows two peers to rendezvous and communicate without exposing any interfaces or ports. Authentication is currently performed using client certificate validation. And the proxy can support as many connections as the host system can support.

Proxy clients are authenticated using X.509 client certificates provided in the secure websocket TLS exchange.

## How is it instantiated

The Proxy includes support for [instantiation via systemd on Linux](https://github.com/cablelabs/micronets-ws-proxy#15-running-the-websocket-proxy-using-systemd) or [as a Docker container](https://github.com/cablelabs/micronets-ws-proxy#16-running-the-websocket-proxy-using-docker).

## What else does it communicate with

Currently the [Micronets Manager](https://github.com/cablelabs/micronets/wiki/Micronets-manager) and its peer [Micronets Gateway](https://github.com/cablelabs/micronets/wiki/Micronets-gateway) - which are paired one-for-one - establish their communication channel by connecting to a common URI on the Websocket Proxy. In production, the gateway and micronets manager establish a secure websocket connection using subscriber and box ID. e.g. "wss://websocket-proxy-address:port/micronets/v1/ws-proxy/sub/8675309/00224dd149bb".

## What APIs it provides

The Websocket Proxy uses the standard TLS and websocket protocol messaging to establish the connection. [A simple protocol is defined by the Proxy](https://github.com/cablelabs/micronets-ws-proxy#5-websocket-message-format) [for performing the peer handshake](https://github.com/cablelabs/micronets-ws-proxy#52-hello-message-definition), [invoking REST APIs on the peers](https://github.com/cablelabs/micronets-ws-proxy#53-rest-request-definition), and [performing asynchronous notifications](https://github.com/cablelabs/micronets-ws-proxy#55-event-message-definition).

## Link(s) to details on how to build

Instructions for building and running the Websocket Proxy [can be found in the Micronets Websocket Proxy README] (https://github.com/cablelabs/micronets-ws-proxy#1-quick-start)

## Link(s) to details on how to deploy

Instructions for deploying the Websocket Proxy [via Linux systemd](https://github.com/cablelabs/micronets-ws-proxy#15-running-the-websocket-proxy-using-systemd) and [via a Docker container](https://github.com/cablelabs/micronets-ws-proxy#16-running-the-websocket-proxy-using-docker) can be found in the Micronets Websocket Proxy.

Instructions for [generating the Proxy's server cert/key](https://github.com/cablelabs/micronets-ws-proxy#2-setting-up-proxy-authorization-using-certificates) [generating the Proxy's server cert/key](https://github.com/cablelabs/micronets-ws-proxy#2-setting-up-proxy-authorization-using-certificates), [generating the peer client certs/keys](https://github.com/cablelabs/micronets-ws-proxy#23-generating-the-cert-to-be-used-for-the-micronets-manager), and [generating the root certificate/key used for validating/signing the server and client certs](https://github.com/cablelabs/micronets-ws-proxy#21-generating-the-shared-root-certificate-used-for-websocket-communication) are also contained in the Proxy README.

## Link(s) to API docs

The [Websocket Proxy protocol](https://github.com/cablelabs/micronets-ws-proxy#5-websocket-message-format) is documented in the Micronets Websocket Proxy README