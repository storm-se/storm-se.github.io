---
title: "OpenID connect authentication"
linkTitle: "OIDC authentication"
weight: 3
noComment: true
description: >
  In this section we describe how to configure the OpenID connect authentication
---

Starting with version 1.3.0, StoRM WebDAV supports OpenID Connect
authentication on its storage area browser application (i.e., the thing you get
when you point your browser to a StoRM WebDAV instance and that you use to
browse the storage area contents).

To enable OpenID Connect authentication you need:

- a trusted OpenID Connect provider, e.g. INDIGO IAM for WLCG
- a client registered in such provider with the `authorization_code` grant type
  enabled; instructions on how to register a client are typically provided by
  the OpenID provider

OpenID Connect authentication must be explicitly enabled in
`/etc/storm-webdav/config/application.yml`, as follows:

```yaml
oauth:
  enable-oidc: true
```

StoRM WebDAV leverages the [OpenID Connect support provider by Spring security libraries][spring-oidc-support].
Below an example is given for the WLCG IAM OpenID Connect provider:

```yaml
spring:
  security:
    oauth2:
      client:
        provider:
          wlcg:
            issuer-uri: https://wlcg.cloud.cnaf.infn.it/
        registration:
          wlcg:
            provider: wlcg
            client-name: WLCG IAM
            client-id: PUT_YOUR_CLIENT_ID_HERE
            client-secret: PUT_YOUR_CLIENT_SECRET_HERE
            scope:
              - openid
              - profile
              - wlcg.groups
```

[spring-oidc-support]: https://docs.spring.io/spring-boot/docs/2.1.12.RELEASE/reference/html/boot-features-security.html#boot-features-security-oauth2-client
