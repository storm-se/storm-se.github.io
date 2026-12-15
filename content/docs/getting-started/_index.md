---
title: "Getting Started"
linkTitle: "Getting Started"
weight: 2
noComment: true
description: >
  This section provides all the information about deploying and configuring StoRM services.
---

## Prerequisites

### Platform

All StoRM components support the RHEL platform.
There are no specific minimum hardware requirements but it is advisable to have at least 4GB of RAM on Backend host.

### Extended Attribute support

StoRM uses the Extended Attributes (EA) on files to store some metadata related to the file (e.g. the checksum value); therefore in order to ensure a proper running, the EA support needs to be enabled on the underlying file system and work properly.

If the _getfattr_ and _setfattrl_ commands are not available on your host, install `attr` package:

```shell
dnf install attr
```

To check if all properly works, try to set an extended attribute to a test file:

```shell
touch testfile
setfattr -n user.testea -v test testfile
```

It should return:

```shell
$ getfattr -d testfile
# file: testfile
user.testea="test"
```

To enable EA (if needed) you must add the `user_xattr` property to the relevant file systems in your `/etc/fstab` file.
For example:

```fstab
/dev/hda3     /storage     ext3     defaults,acl,user_xattr     1 2
```

Then you need to remount the affected partitions as follows:

```shell
mount -o remount /storage
```

### FQDN Hostname

Hostname must be a _Fully Qualified Domain Name_ (FQDN).

To check if your hostname is a FQDN, run:

```shell
hostname -f
```

The command must return the host FQDN.

If you need to correct it and you are using bind or NIS for host lookups, you can change the FQDN and the DNS domain name, which is part of the FQDN, in the `/etc/hosts` file.

```hosts
# Do not remove the following line, or various programs
# that require network functionality will fail.
127.0.0.1       MYHOSTNAME.MYDOMAIN MYHOSTNAME localhost.localdomain localhost
::1             localhost6.localdomain6 localhost6
```

Set your own MYHOSTNAME and MYDOMAIN and restart the network service:

```shell
service network restart
```

### Host credentials

Hosts participating to the StoRM-SE which run services such as StoRM Frontend, StoRM Backend, StoRM WebDAV or StoRM Globus GridFTP must be configured with X.509 certificates signed by a trusted Certification Authority (CA).

Usually, the **hostcert.pem** and **hostkey.pem** certificate and private key are located in the `/etc/grid-security` directory.
They must have permission 0644 and 0400 respectively:

```shell
$ ls -l /etc/grid-security/hostkey.pem
-r-------- 1 root root 887 Mar  1 17:08 /etc/grid-security/hostkey.pem

$ ls -l /etc/grid-security/hostcert.pem
-rw-r--r-- 1 root root 1440 Mar  1 17:08 /etc/grid-security/hostcert.pem
```

Check if your certificate is expired as follow:

```shell
openssl x509 -checkend 0 -in /etc/grid-security/hostcert.pem
```

To change permissions, if necessary:

```shell
chmod 0400 /etc/grid-security/hostkey.pem
chmod 0644 /etc/grid-security/hostcert.pem
```

### NTP service

NTP service must be installed and running.

```shell
dnf install ntp
systemctl enable ntpd
systemctl start ntpd
```
