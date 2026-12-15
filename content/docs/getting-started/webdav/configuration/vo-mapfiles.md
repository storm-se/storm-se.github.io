---
title: "VO mapfiles"
linkTitle: "VO mapfiles"
weight: 5
noComment: true
description: >
---

When VO map files are enabled, users can authenticate to the StoRM WebDAV service using the certificate in their browser and be granted VOMS attributes if their subject is listed in one of the supported VO mapfile.
You can configure whether users listed in VO map files will be granted read-only or write permissions in the storage area configuration in the `/etc/storm/webdav/sa.d` directory.

This mechanism is very similar to the traditional Gridmap file but is just used to know whether a given user is registered as a member in a VOMS managed VO and not to map his/her certificate subject to a local unix account.

## How to enable VO map files

VO map files support is disabled by default in StoRM WebDAV.

Set `STORM_WEBDAV_VO_MAP_FILES_ENABLE=true` in `/etc/systemd/system/storm-webdav.service.d/storm-webdav.conf` to enable VO map file support.

### VO map files format and location

A VO map file is a csv file listing a certificate subject, issuer and email for each line.
It can be easily generated for a given VO using the `voms-admin` command line utility.
VO map files by default live in the `/etc/storm/webdav/vo-mapfiles.d` directory.

For each VO, a file named `VONAME.vomap` is put in the `/etc/storm/webdav/vo-mapfiles.d` directory.

#### VO Map file examples

The file `/etc/storm/webdav/vo-mapfiles.d/test.vomap` with the following content:

```csv
/C=IT/O=INFN/OU=Personal Certificate/L=CNAF/CN=Andrea Ceccanti,/C=IT/O=INFN/CN=INFN CA,andrea.ceccanti@cnaf.infn.it
/C=IT/O=INFN/OU=Personal Certificate/L=CNAF/CN=Enrico Vianello,/C=IT/O=INFN/CN=INFN CA,enrico.vianello@cnaf.infn.it
```

will grant the `test` VO membership to clients authenticated with the above subjects.

To generate a VO mapfile for the `cms` VO, you could run the following command:

```shell
voms-admin --host voms.cern.ch --vo cms list-users > /etc/storm/webdav/vo-mapfiles.d/cms.vomap
```
