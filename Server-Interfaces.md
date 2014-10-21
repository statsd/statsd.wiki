# Overview
StatsD supports pluggable [server interfaces](https://github.com/etsy/statsd/blob/master/docs/server_interface.md) and comes with a tcp and upd ones by default. Alternative server interfaces can be distributed and installed as simple npm packages.

## Available interfaces
- [http-interface](https://github.com/msiebuhr/statsd-http-interface) Accepts data over HTTP.