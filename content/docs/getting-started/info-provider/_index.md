---
title: "StoRM Info Provider "
linkTitle: "Info Provider"
weight: 100
noComment: true
description: >
  StoRM Info Provider publishes StoRM storage service information.
---

## Synopsis

**/usr/libexec/storm-info-provider** &lt;options&gt; **configure** | **get-static-ldif** | **get-update-ldif** &lt;options&gt;

## Description

StoRM Info Provider is the component of StoRM in charge of feeding resource BDII with information on the Grid Storage Element and the status of its Storage Areas.

## Installation

StoRM Info Provider can be deployed from packages on the RHEL 9 platform.
At the moment the RPMs are hosted on the [StoRM package beta repository](https://repo.cloud.cnaf.infn.it/service/rest/repository/browse/storm-rpm-beta/redhat9/).

```shell
dnf install storm-info-provider
```

## Usage

StoRM Info Provider is the following runnable Python script:

```shell
/usr/libexec/storm-info-provider
```

which can be executed by specifying a specific action:

- `configure`
- `get-static-ldif`
- `get-update-ldif`

### /usr/libexec/storm-info-provider configure

The `configure` action installs/creates all the necessary files to make BDII able to retrieve information from StoRM service and publish them by following the needed GLUE specifications.
The BDII uses the following three directories to obtain information sources:

```text
/var/lib/bdii/gip/ldif
/var/lib/bdii/gip/provider
/var/lib/bdii/gip/plugin
```

These paths are core system variables specified within the BDII deployment framework.
For a detailed reference on BDII system parameters, global overrides, and environment settings, see the official [CERN TWiki BDII Configuration Reference](https://twiki.cern.ch/twiki/bin/view/LCG/BDII_configuration_variables).
StoRM info provider configure action, by default, creates the provider, plugin and static LDIF file for the GLUE v2 specifications:

```text
/var/lib/bdii/gip/plugin/storm-glue2-plugin
/var/lib/bdii/gip/provider/storm-glue2-provider
/var/lib/bdii/gip/ldif/storm-glue2-static.ldif
```

The configure action creates also several configuration files, used by the providers scripts:

```text
/etc/storm/info-provider/glite-info-glue2-service-storm-endpoint-webdav.conf
/etc/storm/info-provider/glite-info-glue2-service-storm.conf
```

### /usr/libexec/storm-info-provider get-static-ldif

The `get-static-ldif` action can be used to obtain the static LDIF of a particular GLUE specification version.
This output is the same content of the LDIF file saved into /var/lib/bdii/gip/ldif directory during configure execution.

### /usr/libexec/storm-info-provider get-update-ldif

The `get-update-ldif` action can be used to obtain the LDIF that updates the BDII information (for example the information about free/used space for a storage area).
It's used, by default, by the scripts saved into /var/lib/bdii/gip/plugin directory, created launching the info provider script with configure.

## Options

`-h`, `--help`:
Print usage information.

`-v`=_LOG_LEVEL_:
Set the logging level. Values: ‘10’ (DEBUG), ‘20’ (INFO), ‘30’ (WARNING) or ‘40’ (ERROR). Default value: ‘20’ (INFO).

`-o`=_LOG_FILENAME_:
Redirect log messages to a file. LOG_FILENAME contains the file path.

`--url`=_SRR_URL_:
The URL of the SRR report.json file. This parameter is **required**.

## Examples

Examples of how the storm-info-provider script can be run.

```shell
/usr/libexec/storm-info-provider --url <URL> configure
```

StoRM Info Provider provides the integration between StoRM storage service and resource BDII.
This command launches the configure action:

- Initiates a secure HTTPS connection to the remote WebDAV/SRR server specified in the `<URL>`.
- Downloads and parses the report.json.
- Automatically instantiates and refreshes the dynamic provider scripts, making the local Resource BDII capable of publishing the updated service specifications.

To increase log verbosity:

```shell
/usr/libexec/storm-info-provider --url <URL> -v 10 configure
```

To get the Glue v2 static information used by BDII run:

```shell
/usr/libexec/storm-info-provider --url <URL> get-static-ldif
```

To get the current update information (Glue v2) of your StoRM storage service run:

```shell
/usr/libexec/storm-info-provider --url <URL> get-update-ldif
```

The logging information of get-static-ldif and get-update-ldif actions are appended to BDII's log file: `/var/log/bdii/bdii-update.log`.
