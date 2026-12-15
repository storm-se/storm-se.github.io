---
title: "StoRM WebDAV storage area configuration"
linkTitle: "Storage area configuration"
weight: 2
noComment: true
description: >
  How to configure storage areas in StoRM WebDAV.
---

Each storage area is configured by placing a properties file in the `/etc/storm/webdav/sa.d` directory.
StoRM WebDAV will look for configuration in all files ending with `.properties` in this directory.
If no configuration files are found, the service will not start.

## Storage area configuration properties

| _Name_                     | _Description_                                                                                                                | _Required_ | _Example_                               | _Default_ |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------------- | --------- |
| `name`                     | The name of the storage area                                                                                                 | True       | `name=sa`                               | N/A       |
| `rootPath`                 | Root path for the storage area. Files will be served from this path                                                          | True       | `rootPath=/storage/sa`                  | N/A       |
| `accessPoints`             | Comma separated list of storage area access points.                                                                          | True       | `accessPoints=/sa`                      | N/A       |
| `vos`                      | Comma-separated list of VOMS VOs trusted in this storage area                                                                | False      | `vos=atlas`                             | N/A       |
| `orgs`                     | Comma-separated list of OAuth/OpenID Connect token issuers trusted in this storage area                                      | False      | `orgs=https://wlcg.cloud.cnaf.infn.it/` | N/A       |
| `authenticatedReadEnabled` | Enables read access to users authenticated with an X.509 certificate issued by a trusted CA (users without VOMS credentials) | False      | `authenticatedReadEnabled=true`         | false     |
| `anonymousReadEnabled`     | Enables read access to anonymous users                                                                                       | False      | `anonymousReadEnabled=false`            | false     |
| `voMapEnabled`             | Enables VO map files for this storage area                                                                                   | False      | `voMapEnabled=false`                    | true      |
| `voMapGrantsWriteAccess`   | VO map files grants read-only access to storage area files. Use this flag to grant write access to VO map files users        | False      | `voMapGrantsWriteAccess=true`           | false     |
| `orgsGrantReadPermission`  | Enables read access to storage area files to users authenticated using OAuth/OIDC                                            | False      | `orgsGrantReadPermission=false`         | true      |
| `orgsGrantWritePermission` | Enables write access to storage area files to users authenticated using OAuth/OIDC                                           | False      | `orgsGrantWritePermission=false`        | false     |
| `wlcgScopeAuthzEnabled`    | Enables scope-based authorization following the rules imposed by the WLCG JWT profile                                        | False      | `wlcgScopeAuthzEnabled=true`            | false     |
| `fineGrainedAuthzEnabled`  | Enables fine-grained authorization engine for the storage area                                                               | False      | `fineGrainedAuthzEnabled=true`          | false     |
| `tapeEnabled`              | Tape enabled storage area (e.g. stub files and premigrate/migrated xattrs)                                                   | False      | `tapeEnabled=true`                      | false     |
| `minFileSize`              | Minimum file size (bytes)                                                                                                    | False      | `minFileSize=0`                         | 0         |

## Storage area configuration for a flat authorization configuration

### Anonymous access

To grant anonymous read access on the storage area, set `anonymousReadEnabled=true`.

### X.509 authenticated access

To grant anonymous read access to users authenticated with an X.509 certificate issued by a trusted CA (i.e., users without VOMS credentials), set `authenticatedReadEnabled=true`.

### VOMS authorization

Flat VOMS authorization is configured by including the VO that needs to be trusted in the `vos` property of the storage area configuration.

### OAuth/OIDC authorization

Flat OAuth/OIDC authorization is enabled by including the token issuer in the `orgs` property of the storage area configuration.

Note that the token issuer must also be included in the list of trusted issuer for the whole service in the `/etc/storm/webdav/config/application.yml` file.

By default, only read access is granted to the storage area.
To enable write access, set `orgsGrantWritePermission=true`.

#### OAuth authorization example configuration

To trust the `super-provider.example` OAuth/OpenID Connect provider for the storage area `example`, such provider must be listed among the trusted token issuers in `/etc/storm/webdav/config/application.yml:`

```yaml
oauth:
  issuers:
    - name: super-provider
      issuer: https://super-provider.example/
```

**And** in the storage area configuration `/etc/storm/sa.d/example.properties`:

```properties
name=example
rootPath=/storage/example
accessPoints=/example
vos=example
orgs=https://super-provider.example/
```

### WLCG JWT scope-based authorization

Starting with version 1.3.1, StoRM WebDAV introduces support for WLCG JWT profile scope-based authorization (see [capability-based authorization](https://github.com/WLCG-AuthZ-WG/common-jwt-profile/blob/master/profile.md#221-capability-based-authorization-scope)).

For this to work, add the trusted token issuer to the trusted ones (see above) and set `wlcgScopeAuthzEnabled=true`.

By default, adding a token issuer to the list of the trusted ones for a storage area will grant read access to the storage area.
If you want to enforce WLCG scope-based authorization completely, set `orgsGrantReadPermission=false`.
