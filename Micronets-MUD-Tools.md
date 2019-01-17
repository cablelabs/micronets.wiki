## What it does

The Micronets MUD tools contains utilities for parsing, converting, and manipulating Manufacturer Usage Description (MUD) files - including a MUD Manager that provides REST APIs for operating on MUDs.

## How is it instantiated

The MUD Manager can be run as a service either [via Linux systemd](https://github.com/cablelabs/micronets-mud-tools#12-running-the-mud-manager-using-systemd) or [as a Docker container](https://github.com/cablelabs/micronets-mud-tools#13-running-the-mud-manager-using-docker).

## What else does it communicate with

The MUD Manager is currently used as a utility service for the [Micronets Manager](https://github.com/cablelabs/micronets-manager/blob/micronets-manager-integration/README.md) - to retrieve MUD files from a passed URI, parse the MUD, and produce host restriction declarations that can be passed to the associated [Micronets Gateway Service](https://github.com/cablelabs/micronets-gw/blob/master/README.md).

## How to build

Instructions for building and running the MUD Manager can be found [in the MUD Tools README](https://github.com/cablelabs/micronets-mud-tools#11-running-the-mud-manager-manually)

## How to deploy

Instructions for deploying the MUD Manager to Artifactory can be found [in the MUD Tools README](https://github.com/cablelabs/micronets-mud-tools#163-deploying-a-docker-image-to-artifactory)