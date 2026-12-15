---
title: "StoRM Architecture Overview"
linkTitle: "Overview"
weight: 1
noComment: true
description: >
  StoRM is a storage resource manager for disk based storage systems
---

StoRM is a lightweight storage resource manager solution developed at [INFN](https://www.infn.it/), which powers the Italian Tier-1 data center at [INFN-CNAF](https://www.cnaf.infn.it/), as well as more than 30 other sites.
StoRM provides a thin management layer over a POSIX file system, typically a distributed one such as IBM GPFS.

StoRM is a suite of components, which provide a solution for storage management and data
transfers on top of **flexible authentication and authorization mechanisms**, based on:

- X.509 certificates,
- VOMS (Virtual Organization Membership Service) proxies and
- JSON Web Tokens (JWT).

The file access control can be further enforced via POSIX Access Control Lists.

## Service access options

Storm WebDav can be deployed on-premises following the advice in the [Deployment guide][deployment_guide].

[deployment_guide]: /docs/getting-started
