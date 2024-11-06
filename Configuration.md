# Configuration

At the time being, `opcgw` configuration i done through three files:

- `default.toml`, which contains the main sever configuration as well as applications, devices and metrics definition.
- `server.conf`, which contains the opc-ua configuration
- `log4rs.yaml`, which contains the logging configuration

## default.toml

This file contains the main `opcgw` configuration, and a documented example can be found [here](https://github.com/guycorbaz/opcgw/blob/master/config/default.toml).

## server.conf

At the time being, system configuration and opc ua configuration are split between two files. This could change in the future, but nothing is planned at the moment.

The `server.conf` file given [here](https://github.com/guycorbaz/opcgw/blob/master/config/server.conf) can be used for testing purposes, but it needs to be adapted to your needs. This is especially the case for the authentication part if you work in a secured environment.

## log4rs.yaml

An example of configuration can be found [here](https://github.com/guycorbaz/opcgw/blob/master/config/log4rs.yaml). In normal usage, it is not necessary to modify it.