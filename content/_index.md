+++
title = "StoRM"
linkTitle = "StoRM"

+++

{{< blocks/cover title="StoRM" >}}
<!-- markdownlint-disable -->
<div class="mx-auto">
  <a class="btn btn-lg btn-primary me-3 mb-4" href="{{< relref "/docs" >}}">
    Documentation <i class="fas fa-circle-right ms-2"></i>
  </a>
  <a class="btn btn-lg btn-secondary me-3 mb-4" href="https://github.com/italiangrid/storm-webdav">
    GitHub <i class="fab fa-github ms-2"></i>
  </a>
  <p class="lead mt-5">StoRM (STOrage Resource Manager) is a light, scalable, flexible, high-performance, file system independent, storage manager service for generic disk based storage system.</p>
  <div class="mx-auto mt-5">
    {{< blocks/link-down color="info" >}}
  </div>
</div>
<!-- markdownlint-restore -->
{{< /blocks/cover >}}

{{< blocks/section type="row" >}}

{{% blocks/feature icon="false" title="StoRM WebDAV" %}}

StoRM is adopted in the context of WLCG computational Grid framework.
It provides data management capabilities in a Grid environment to share, access and transfer data among heterogeneous and geographically distributed data centers.

{{% /blocks/feature %}}

{{% blocks/feature icon="false" title="StoRM Tape" %}}

StoRM works on any POSIX filesystems, but was built to bring in the Grid the advantages of high performance storage systems based on cluster file system (such as GPFS from IBM or Lustre from Sun Microsystems), supporting direct access (native POSIX I/O call) to shared files and directories, as well as other standard Grid access protocols.

{{% /blocks/feature %}}

{{% blocks/feature icon="false" title="StoRM Info Provider" %}}

StoRM Info Provider publishes StoRM storage service information.

{{% /blocks/feature %}}

{{< /blocks/section >}}
