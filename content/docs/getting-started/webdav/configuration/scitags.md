---
title: "SciTags"
linkTitle: "SciTags"
weight: 10
noComment: true
description: >
  SciTags support in StoRM WebDAV.
---

Scientific network tags (SciTags) is an initiative promoting identification of the science domains and their high-level activities at the network level.

[Learn more about SciTags](https://scitags.org/)

StoRM WebDAV supports the `SciTag` HTTP header.

To correctly mark the network packets and/or network flows, you need to install and configure a flow monitoring daemon.
Two implementations are supported: [flowd](https://github.com/scitags/flowd) and [flowd-go](https://github.com/scitags/flowd-go).

## Using flowd

Configure _flowd_ to use the `np_api` plugin nd the `udp_firefly` backend.

Example Puppet template (`/etc/flowd/flowd.cfg`):

```toml
PLUGIN='np_api'
BACKEND='udp_firefly'
FLOW_MAP_API='https://scitags.docs.cern.ch/api.json'
IP_DISCOVERY_ENABLED=True
UDP_FIREFLY_DST='collector.scitags.org'
```

## Using flowd-go

Alternatively, you can use _flowd-go_, the Go implementation of the SciTags flow monitoring daemon.

Example Puppet template (`etc/flowd-go/conf.yaml`):

```yaml
plugins:
  namedPipe:
    pipePath: "/var/run/flowd"

backends:
  firefly:
    {
      stun: {},
      sendToCollector: true,
      collectorAddress: "collector.scitags.org",
    }
```
