<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Addresses

`client` takes the daemon's address the way `DOCKER_HOST` writes it:

| Address | What it is |
|---|---|
| `tcp://host[:port]` | the daemon's plain HTTP port (2375 when no port is given) |
| `https://host[:port][/path]` | a TLS proxy in front of the socket, optionally under a path |
| `unix:///var/run/docker.sock` | refused for now (see below) |

**Why no `unix://` yet.** The daemon's home is its Unix socket, but the
bundled `http` module speaks HTTP over TCP only (`net` has `unix:`
addresses since 0.29.0, but `http` cannot use them). `client("unix://...")` throws a `DockerError`
saying so, with the two ways around it: expose the socket on loopback TCP,
or put an https proxy in front of it. The address is the only place a
transport appears, so when `http` can reach a socket, `unix://` starts
working without a change to any call.

**`tcp://` is root on that machine.** The plain port has no
authentication and no encryption: whoever reaches it can start a
privileged container that mounts the host's disk. So the deck sends to a
`tcp://` address only on this machine (`127.0.0.1`, `localhost`, `[::1]`)
unless `withPlainHttp` says otherwise; the check runs on every request, so
`withPlainHttp(client(...))` works. For a daemon elsewhere, tunnel its
socket over SSH to a local port, or use a socket proxy over https with
`withToken` or `withBasicAuth` (see [Connecting](connecting.md)).
The daemon's own TLS port (2376, `--tlsverify`) wants a client
certificate, which neither `http` nor `net` can present yet.
