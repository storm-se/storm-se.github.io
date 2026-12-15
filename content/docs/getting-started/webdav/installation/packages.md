---
title: "Installation with packages"
linkTitle: "Installation with packages"
weight: 2
noComment: true
description: >
  StoRM WebDAV service installation using RPM packages.
---

StoRM WebDAV can be deployed from packages on supported RHEL platforms.
The RPMs are hosted on the [StoRM package stable repository](https://repo.cloud.cnaf.infn.it/service/rest/repository/browse/storm-rpm-stable/).

Before installing StoRM WebDAV, make sure you have the needed [repositories][repo].

Install the repo file:

```shell
dnf install storm-webdav
```

## Configuring the StoRM WebDAV service

For details, see the [Configuration guide](/docs/getting-started/webdav/configuration).

**Important**: Before starting the service you need to configure storage areas (see [storage-area-configuration][storage-area]).

## Service operation

### Starting and stopping the service

In order to start the service type:

```shell
systemctl start storm-webdav
```

Stop the service with:

```shell
systemctl stop storm-webdav
```

### Service status

To check the service status type:

```shell
systemctl status storm-webdav
```

Check that the service responds with:

```shell
$ curl http://localhost:8085/actuator/health -s | jq
{
  "status": "UP"
}
```

Get the service metrics at the following URL:

```shell
$ curl http://localhost:8085/status/metrics?pretty=true -s | jq
{
  "version" : "4.0.0",
  "gauges" : {
    "jvm.gc.G1-Old-Generation.count" : {
      "value" : 0
    },
    "jvm.gc.G1-Old-Generation.time" : {
      "value" : 0
    }
    ...
}
```

### Service logs

The service logs live in the `/var/log/storm/webdav` directory.

Here the following logs are saved:

- `storm-webdav-server.log`, which provides the main service log;
- `storm-webdav-server-access.log`, which provides the http access log.

### Access points

A storage area named `sa` is accessible by default at the URL `https://hostname:8443/sa`.

If the service is configured such to allow anonymous access, the default URL is `http://hostname:8085/sa`.

[repo]: /docs/getting-started/repositories/
[storage-area]: /docs/getting-started/webdav/configuration/storage-area-configuration/
