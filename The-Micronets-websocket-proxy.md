## Abstract/What it does

The Micronets Websocket Proxy allows peers to establish a secure websocket channel by connecting to a common URI on the Proxy. This allows two peers to connect and communicate without exposing any interfaces or ports.

Proxy clients are authenticated using X.509 client certificates provided in the secure websocket TLS exchange.

## How is it instantiated

The Proxy source includes support for instantiation via systemd on Linux or as a Docker container.

## What else does it communicate with

Currently the Micronets Manager and its peer Micronets Gateway establish their communication channel by connecting to a common URI on the Websocket Proxy. e.g. They both establish a secure websocket connection using subscriber and box ID, such as "wss://websocket-proxy-address:port/micronets/v1/ws-proxy/sub/8675309/00224dd149bb".

## What API's it provides

The Websocket Proxy uses the standard TLS and websocket protocol messaging to establish the connection. A simple protocol is defined by the Proxy for performing the initial handshake, invoking REST APIs on the peers, and performing asynchronous notifications.

## Link(s) to details on how to build

Instructions for building and running the Websocket Proxy can be found in the Micronets Websocket Proxy README

## Link(s) to details on how to deploy

Instructions for deploying the Websocket Proxy can be found in the Micronets Websocket Proxy README

## Link(s) to API docs

The Websocket Proxy protocol is document in the Micronets Websocket Proxy README