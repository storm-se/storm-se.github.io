---
title: "Installation with Docker"
linkTitle: "Installation with Docker"
weight: 10
noComment: true
description: >
  StoRM WebDAV service installation using Docker
---

The Storm WebDAV service is available from the following Docker Hub repository:

[italiangrid/storm-webdav](https://hub.docker.com/r/italiangrid/storm-webdav/)

The docker image tag corresponding to the latest version is: `italiangrid/storm-webdav:latest`.

## Configuring the StoRM WebDAV service

Create the `docker-compose.yml` file in the deployment directory.
Set the environment variables required by the StoRM WebDAV service in this file and configure the Storage Area.

An example of a `docker-compose.yml` file is given below:

```yaml
services:
  webdav:
    image: italiangrid/storm-webdav:latest
    container_name: storm-webdav
    restart: unless-stopped

    ports:
      - "8443:8443"
      - "127.0.0.1:8085:8085"

    environment:
      TZ: UTC
      STORM_WEBDAV_HOSTNAME_0: storm.test.example
      STORM_WEBDAV_CERTIFICATE_PATH: /etc/grid-security/storm-webdav/storm_test_example.cert.pem
      STORM_WEBDAV_PRIVATE_KEY_PATH: /etc/grid-security/storm-webdav/storm_test_example.key.pem
      STORM_WEBDAV_REQUIRE_CLIENT_CERT: "true"
      STORM_WEBDAV_JVM_OPTS: -Xms1024m -Xmx1024m

    volumes:
      - /storage/authX:/storage/authX
      - ./config/sa.d:/etc/storm/webdav/sa.d:ro
      - /etc/grid-security/storm-webdav:/etc/grid-security/storm-webdav:ro
      - /etc/grid-security/certificates:/etc/grid-security/certificates:ro
      - /etc/grid-security/vomsdir:/etc/grid-security/vomsdir:ro

    healthcheck:
      test:
        - CMD
        - curl
        - -fsS
        - http://localhost:8085/.storm-webdav/actuator/health
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
```

**Note:** The host name, certificate paths, and Storage Area paths must correspond to the deployment environment.
The example assumes that the CA and VOMS directories have already been populated.
The storage directory must be writable by the container process where write access is required.

**Storage Area permissions:** Depending on the permissions configured on the host filesystem, the container may need additional group memberships to access the Storage Area.
In this case, Docker Compose supports the `group_add` directive to specify supplementary group IDs.
The group ID must match the appropriate group on the host system.

For further details about the available environment variables and Storage Area configuration, see the [Configuration guide](/docs/getting-started/webdav/configuration).

## Running the container

Navigate to the deployment directory and start the StoRM WebDAV service:

```shell
docker compose up -d
```

Check whether the StoRM WebDAV container is running:

```shell
docker compose ps
```

Inspect the service logs and check for startup errors:

```shell
docker compose logs -f webdav
```
