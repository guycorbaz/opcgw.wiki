# Configuration

At the time being, `opcgw` configuration i done through three files:

- `config.toml`, which contains the main sever configuration as well as applications, devices and metrics definition.
- `log4rs.yaml`, which contains the logging configuration

## config.toml

This file contains the main `opcgw` configuration, and a documented example can be found [here](https://github.com/guycorbaz/opcgw/blob/master/config/config.toml).

## log4rs.yaml

An example of configuration can be found [here](https://github.com/guycorbaz/opcgw/blob/master/config/log4rs.yaml). In normal usage, it is not necessary to modify it.