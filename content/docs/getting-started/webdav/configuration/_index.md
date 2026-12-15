---
title: "StoRM WebDAV configuration guide"
linkTitle: "Configuration guide"
weight: 2
noComment: true
description: >
  In this section we describe how to configure the StoRM WebDAV service.
---

## Service configuration defaults

The StoRM WebDAV service configuration in case of [deployment with packages](/docs/getting-started/webdav/installation/packages) lives in the `/etc/systemd/system/storm-webdav.service.d/storm-webdav.conf` file.
Typically the configuration works out of the box, but changes are required, for instance, to enable third-party transfer support.

StoRM WebDAV can also be configured using (one or more) YAML files.

You can find an empty YAML configuration file in `/etc/storm/webdav/config/application.yml` together with a `README.md` file in the same directory that provides configuration instructions.

That configuration file is used to override settings in the configuration file embedded in the StoRM WebDAV JAR package.

You can consult to see what are the [default settings on GitHub](https://github.com/italiangrid/storm-webdav/blob/master/src/main/resources/application.yml).

### Memory

You should give a reasonable amount of memory to StoRM WebDAV to do its work.
The amount depends on the number of concurrent requests that the server needs to handle.

A good starting point is giving the server 2GB of heap memory, by setting the following env variable:

```env
STORM_WEBDAV_JVM_OPTS=-Xms2048m -Xmx2048m
```

In general, allowing for `256Mb + (# threads * 6Mb)` should give StoRM WebDAV enough memory to do its work.

### Threadpool sizes

The size of the thread pool used to serve incoming requests and third-party-copy requests can be set with the following variables:

```yaml
tpc:
  max-connections: 200
  max-connections-per-route: 150
  progress-report-thread-pool-size: (# of cores of your machine)

storm:
  connector:
    max-connections: 300
    max-queue-size: 900
```

### Conscrypt

Conscrypt can improve TLS performance and can be enabled as follows:

```yaml
tpc:
  use-conscrypt: true

storm:
  tls:
    use-conscrypt: true
    enable-http2: true
```

### Use `/dev/urandom` for random number generation

Using `/dev/random` can lead to the service being blocked if not enough entropy is available in the system.

To avoid this scenario, use `/dev/urandom`, by setting the JVM options as follows:

```env
STORM_WEBDAV_JVM_OPTS=-Xms2048m -Xmx2048m -Djava.security.egd=file:/dev/./urandom
```

## Configure the service with Puppet

The [StoRM puppet module][storm-puppet] can be used to configure the service on RHEL.

We recommend to use directly the StoRM WebDAV YAML configuration to tune your deployment configuration, instead of using variables defined at the puppet level, i.e.:

```puppet
class { 'storm::webdav':
  hostnames => ['storm-webdav.test.example'],
}
...
storm::webdav::application_file { 'application.yml':
  source => 'puppet:///the/path/to/the/application.yml',
}

```

[storm-puppet]: https://github.com/italiangrid/storm-puppet-module
