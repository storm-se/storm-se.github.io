---
title: "Repositories"
linkTitle: "Repositories"
weight: 1
noComment: true
description: >
  Before installing StoRM components, make sure you have the needed **repositories**.
---

StoRM packages can be obtained from both StoRM product team package repository and UMD 5 repository.
EPEL and EGI Trust Anchors repositories are also required.

## EPEL

StoRM requires [EPEL](https://docs.fedoraproject.org/en-US/epel/) repositories.
Install them as follows:

```shell
dnf install epel-release
```

## EGI Trust Anchors

Install _EGI Trust Anchors repository_ by following [EGI instructions][egi-instructions].

In short:

```shell
curl https://repository.egi.eu/sw/production/cas/1/current/repo-files/EGI-trustanchors.repo -o /etc/yum.repos.d/EGI-trustanchors.repo
dnf install ca-policy-egi-core
```

[egi-instructions]: https://wiki.egi.eu/wiki/EGI_IGTF_Release#Using_YUM_package_management

## UMD

StoRM requires UMD repositories.
First of all you should install UMD PGP key:

```shell
rpm --import http://repository.egi.eu/sw/production/umd/UMD-RPM-PGP-KEY
```

Then, install latest UMD 5 repository for AlmaLinux 9 as follows:

```shell
dnf localinstall https://repository.egi.eu/repository/umd/5/al9/release/x86_64/umd-release-5.0.0-1.al9.alma.noarch.rpm
```

More information about UMD installation can be found on [EGI website](https://repository.egi.eu/umd/distribution.html?id=5).

### **StoRM Product Team**

The latest certified StoRM packages can be found in the StoRM production repository:

- [Browse packages][stable-storm-repoview]

Note that you should also have UMD repositories installed (as detailed above) for your setup to work as expected.

To install the StoRM production repository files, run the following command (as root):

```shell
yum-config-manager --add-repo https://repo.cloud.cnaf.infn.it/repository/storm/storm-stable.repo
```

[stable-storm-repoview]: https://repo.cloud.cnaf.infn.it/service/rest/repository/browse/storm-rpm-stable/
