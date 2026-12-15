+++
date = 2026-12-11
title = "StoRM WebDAV 1.15.0: TPC performance improvements"
linkTitle = "StoRM WebDAV 1.15.0"
description = "StoRM WebDAV 1.15.0 contains a big performance improvement to TPC and PUT performance, fixes to PerfMarker and SciTags, and other improvements"
author = "Luca Bassi"
+++

[StoRM WebDAV 1.15.0](https://github.com/italiangrid/storm-webdav/releases/tag/v1.15.0) contains a big performance improvement to TPC and PUT performance, fixes to PerfMarker and SciTags, and other improvements.

## How we found a bottleneck in TPCs

During a mini DC with LHCb at the end of November, we observed an high load on servers with StoRM WebDAV.
We decided to get a flamegraph using [Async-profiler](https://github.com/async-profiler/async-profiler) to try to find the cause of the load.

The flamegraph shows that more than 75% of time is spent on the `growIfNeeded` method of `BufferedOutputStream`.

![A flamegraph showing 75% of the time spent on the growIfNeeded method](flamegraph-growIfNeeded.png)

`growIfNeeded` is called by the `write` method of the output stream used to write the file received by a pull-mode TPC.
[`growIfNeeded`](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/io/BufferedOutputStream.java#L133) checks if the buffer needs to grow to fit the additional bytes.
In our case the initial buffer is equal to the maximum, so this method is always no-op (the condition `bufSize < maxBufSize` is always false).

Let's explore what StoRM WebDAV was doing before the patch.
A [`StormCountingOutputStream`](https://github.com/italiangrid/storm-webdav/blob/v1.14.0/src/main/java/org/italiangrid/storm/webdav/tpc/utils/StormCountingOutputStream.java) was [created](https://github.com/italiangrid/storm-webdav/blob/v1.14.0/src/main/java/org/italiangrid/storm/webdav/tpc/http/HttpTransferClient.java#L150), wrapped by a `Adler32ChecksumOutputStream`.
`StormCountingOutputStream` extends `FilterOutputStream` that implements a [`write` method](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/java.base/share/classes/java/io/FilterOutputStream.java#L114) that is documented to be inefficient: when writing an array of bytes it calls the write for each byte.

> The `write` method of `FilterOutputStream` calls the `write` method of one argument on each `byte` to output.
> Note that this method does not call the `write` method of its underlying output stream with the same arguments. Subclasses of `FilterOutputStream` should provide a more efficient implementation of this method.

-- Source: [FilterOutputStream Java documentation](<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/FilterOutputStream.html#write(byte%5B%5D,int,int)>)

`StormCountingOutputStream` was not overriding the `FilterOutputStream`'s `write`, so for each megabyte written to disk the `growIfNeeded` method was uselessly called a million time.

Because `StormCountingOutputStream` was just used to save a path and to wrap a `CountingOutputStream` (that is `final` so we were extending `FilterOutputStream`), and now is always wrapped by `Adler32ChecksumOutputStream`, we decided to use this class to save the path and use `CountingOutputStream` directly that correctly overrides the inefficient `write` method.

The patch can be seen in the commit [`0452aae`](https://github.com/italiangrid/storm-webdav/commit/0452aae3d7aa0c0ba83b69c1c220ce2ac71aa041).

To simplify the code, the custom implementation to copy bytes between the input stream from the HTTP client to the file output stream was [replaced with the `transferTo` method](https://github.com/italiangrid/storm-webdav/commit/f5fe1ace1deae70edbb5e1d342d8409f7011985f).

After these changes the flamegraph no longer shows the long bar corresponding to the `growIfNeeded` method, and we saw much lower load on servers.

![A flamegraph showing that the growIfNeeded doesn't occupy the majority of time](flamegraph-transferTo.png)

## Sending connection information in PerfMarker

During [WLCG Workshop 2026](https://indico.cern.ch/event/1655190/), it was reported that CNAF Tier-1 traffic wasn't correctly marked as IPv4 or IPv6 because `RemoteConnections`/`Connection` were not present.
This information was already included from [last year](https://github.com/italiangrid/storm-webdav/commit/20510237e642b3fe2063a63ea14230c00514dfe0), but because the information is obtained when the socket is upgraded to TLS and connection reuse was enabled, it was actually included only in first request of a socket and not in every request.
For the same reason, SciTag start fireflies often were not sent.
This release [disables connection](https://github.com/italiangrid/storm-webdav/commit/48db8c5ccfda58246559ee2a3caac656416afc10) reuse to avoid these problems.

In this release at [least one in progress PerfMarker is sent](https://github.com/italiangrid/storm-webdav/commit/8767756ec43594dc20d1135758ccaa84e699ea7b).
Before, if the transfer was shorter than 5 seconds, no in progress PerfMarker containing connection information was sent.

## Other improvements

PUT requests now [buffer writes](https://github.com/italiangrid/storm-webdav/commit/8767756ec43594dc20d1135758ccaa84e699ea7b).

As [requested by experiments](https://github.com/italiangrid/storm-webdav/issues/198) (and WLCG JWT profile) `storage.create` scope [permits stat (`HEAD` requests) of parent folders](https://github.com/italiangrid/storm-webdav/commit/22f825b9f6bd7c463ffffe6ccd544980a46e38d5).

The default trust anchors refresh interval is now [1 hour](https://github.com/italiangrid/storm-webdav/commit/882ee25a1243f2144b897938041cfeb273568e7a) to align with [`fetch-crl` behaviour](https://github.com/italiangrid/storm-webdav/issues/213).

You can read all the news on the [changelog](https://github.com/italiangrid/storm-webdav/blob/main/CHANGELOG.md#1150-2026-12-11).
