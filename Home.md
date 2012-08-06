## What is StatsD?

[StatsD](http://codeascraft.etsy.com/2011/02/15/measure-anything-measure-everything/) is a front-end proxy for the Graphite/Carbon metrics server, originally written by Etsy's Erik Kastner. 
It is based on ideas from Flickr and this post by Cal Henderson: [Counting and Timing](http://code.flickr.com/blog/2008/10/27/counting-timing/).
The server was written in Node, though there have been implementations in other languages since then.

## The StatsD [[Protocol]]

Coming soon...

## Server Implementations

* [Py-Statsd](https://github.com/sivy/py-statsd) -- Server and Client
* [Ruby-Statsd](https://github.com/fetep/ruby-statsd) -- Ruby server
* [statsd-c](https://github.com/jbuchbinder/statsd-c) -- Server in C
* [gographite](https://github.com/amir/gographite) -- Server in Go
* [statsdpy](https://github.com/pandemicsyn/statsdpy) -- Python/eventlet Server

## Client Implementations

* [Net::Statsd](https://github.com/cosimo/perl5-net-statsd) -- Perl client, also available on [CPAN](https://metacpan.org/module/Net::Statsd)
* [Net::StatsD::Client](https://github.com/sivy/statsd-client) -- Perl client, not available on CPAN
* [Py-Statsd](https://github.com/sivy/py-statsd) -- Server and Client
* [Node-Statsd](https://github.com/sivy/node-statsd) -- Node.js client
* [node-statsd-client](https://github.com/msiebuhr/node-statsd-client) -- Node.js client
* [node-statsd-instrument](https://github.com/syrio/node-statsd-instrument) -- Node.js client
* dawanda's [Statsd-Client](https://github.com/dawanda/statsd-client) -- Ruby client
* [Python-Statsd](https://github.com/WoLpH/python-statsd) -- Python client
* [Django-Statsd](https://github.com/WoLpH/django-statsd) -- Django client
* [PHP client](https://gist.github.com/1065177/5f7debc212724111f9f500733c626416f9f54ee6)
* [php-statsd](https://github.com/seejohnrun/php-statsd) and Spark
* [Clojure client](https://github.com/pyr/clj-statsd)
* [io-statsd](https://github.com/seejohnrun/io-statsd) -- StatsD Client for Io
* [Statsd over SLF4J](https://github.com/nzjess/statsd-over-slf4j) -- Java client with SLF4J logging tie-in
* [pystatsd](https://github.com/jsocol/pystatsd) -- Python client
* [C client](https://github.com/romanbsd/statsd-c-client) -- A trivial C client
* [play-statsd](https://github.com/vznet/play-statsd) -- Play Framework 2.0 client for Java and Scala
* [NStatsD.Client](https://github.com/robbihun/NStatsD.Client) -- .NET 4.0 client
* [go-statsd-client](https://github.com/cactus/go-statsd-client) -- Simple Go client

## Backends
See [Backends](https://github.com/etsy/statsd/wiki/Backends)