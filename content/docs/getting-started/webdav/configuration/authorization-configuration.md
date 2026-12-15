---
title: "Fine-grained authorization"
linkTitle: "Fine-grained authorization"
weight: 4
noComment: true
description: >
  How to configure fine-grained authorization in StoRM WebDAV.
---

Up to version 1.2.0, StoRM WebDAV supported only flat authorization on storage areas (see [Storage area configuration][storage-area-conf]).
This means that the same access privileges would be granted to all the members of trusted VOMS Virtual Organization, or OpenID Connect/OAuth token issuer.

This authorization model is good enough in many scientific computing scenarios, and is the main one in use in WLCG computing.

Starting with version 1.3.1, StoRM WebDAV introduces a new authorization engine that allows for fine-grained authorization.
It's possible to define access policies for individual files/folders in the storage area, and targeting specific authenticated users or group of users.

More flexibility means also more configuration complexity.
To enable fine-grained authorization on a storage area, set `fineGrainedAuthzEnabled=true`.

Fine-grained authorization policies are defined using spring application configuration YAML files, i.e., typically by editing the file `/etc/storm/webdav/config/application.yml`.

An example set of policies is given below:

```yaml
storm:
  authz:
    policies:
      - sa: example
        actions:
          - list
          - read
        effect: permit
        description: Grant read access to users in the /example/read group
        principals:
          - type: oauth-group
            params:
              iss: https://vo.example/
              group: /example/read

      - sa: example
        actions:
          - all
        effect: permit
        description: Grant write access to /example/write-area to /example/write users
        principals:
          - type: oauth-group
            params:
              iss: https://vo.example/
              group: /example/write
        paths:
          - /write-area/**
```

The first policy grants read access to the whole `example` storage area to members of group `/example/read`, as asserted by the trusted OAuth token issuer `https://vo.example`.

The second policy grants all privileges to members of group `/example/write` to the path `/write-area`, and all its subpaths, as defined in the context of the storage area, i.e. below any of the access points defined for that storage area. So, assuming that the `example` storage area is configured to have a single access point, `/example`, the policy will apply to `/example/write-area` and all its subpath.

## Fine-grained authorization policies

A fine-grained authorization policy defines access rules to directory and files in the context of a storage area.
In detail, an access policy defines access rules that regulate which actions on which resources are allowed for a set of principals.

- _Actions_, in this context, are read, write, list and delete operations on files and directories.
- _Resources_ are files and directories.
- _Principals_ are authenticated entities (i.e., users or agents).

Policies are defined in the context of a storage area, and are applied in order following a _first-applicable principle_.
This means that the first policy found in the list that matches an incoming request will be applied when rendering an authorization decision.

The authorization engine activates a policy only when the request details (principal, action, and target) align with the policy criteria.

A policy contains the following directives:

- `sa`: The name of the storage area to which the policy applies.

- `actions`: a list of actions that the policy is authorizing. Possible values:

  - `list`: the ability to list directory contents
  - `read`: the ability to read files
  - `write`: the ability to write files and create directories
  - `delete`: the ability to delete files/directories
  - `all`: a catchall for all other actions

- `paths`: the list of paths, within the storage area, the policy applies to. If omitted, the policy will apply to all paths.

  To match a directory and all its contents, use a wildcard like the
  following: `/some/dir/**`

- `effect`:

  - `permit`: defines a permit policy
  - `deny`: defines a deny policy

- `description`: A textual description of the policy. This is a required field, and is mainly useful to help debugging authorization problems.

- `principals`: a list of principals that the policy will apply to.

  Simple principal types are defined by a string value, while complex principal types require parameters.
  For example, the `anyone` principal is a simple principal type, while the `jwt-group` principal is a complex type that requires two parameters: the token issuer URI, and the group name.

  | _Principal_              | _Type_  | _Description_                                                                                  | _Parameters_                                          |
  | ------------------------ | ------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
  | `anyone`                 | simple  | will match any user (authenticated or not)                                                     | N/A                                                   |
  | `any-authenticated-user` | simple  | will match any authenticated user                                                              | N/A                                                   |
  | `anonymous`              | simple  | will match any anonymous user                                                                  | N/A                                                   |
  | `vo`                     | complex | will match authenticated users presenting a valid VOMS credential for a given VO               | `vo`: the name of the VO                              |
  | `vo-map`                 | complex | will match authenticated mapped to a VO through a vomap configuration                          | `vo`: the name of the VO                              |
  | `fqan`                   | complex | will match authenticated users presenting a valid VOMS credential that contains the given FQAN | `fqan`: the VOMS fqan                                 |
  | `jwt-group`              | complex | will match authenticated users with valid JWT token and belonging to the given group           | `iss`: the token issuer, `group`: the group name      |
  | `jwt-scope`              | complex | will match authenticated users with valid JWT token bearing the requested scope                | `iss`: the token issuer, `scope`: the scope           |
  | `jwt-issuer`             | complex | will match authenticated users with valid JWT token issued by the required token issuer        | `iss`: the token issuer                               |
  | `jwt-subject`            | complex | will match authenticated users with valid JWT token and presenting the requested subject claim | `iss`: the token issuer, `sub`: the subject           |
  | `x509-subject`           | complex | will match authenticated users presenting a valid x.509 credential and a given subject         | `subject`: the certificate subject, in RFC2253 format |

## Examples

```yaml
storm:
  authz:
    policies:
      - sa: example
        actions:
          - list
          - read
        effect: permit
        paths:
          - /read-only/**
        description: Grant read access to any authenticated user to /read-only data
        principals:
          - type: anyone

      - sa: example
        actions:
          - all
        effect: permit
        description: Grant read/write access to the whole sa to /example/admins group members
        principals:
          - type: jwt-group
            params:
              iss: https://iam.example
              group: /example/admins

          - type: fqan
            params:
              fqan: /example/admins
```

The policies above grant:

- read-only access to anyone on the `/read-only` folder, in the `example` storage area
- all access to the `example` storage area to users in the group `/example/admins`, authenticated with VOMS or OpenID Connect

[storage-area-conf]: /docs/getting-started/webdav/configuration/storage-area-configuration/##Storage-area-configuration-for-a-flat-authorization-configuration
