<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# @deckyard/docker

A client for the [Docker™ Engine API](https://docs.docker.com/reference/api/engine/),
the versioned REST / JSON API the `docker` command itself talks to, and
which Podman™'s compatible service serves too. A Jennifer program can run
throwaway containers, build and pull images, read logs and a stats sample,
and look after networks and volumes without shelling out to `docker`.

**Infrastructure as Code (IaC).** Containers, images, networks and volumes
can be provisioned from a Jennifer program kept in version control and
reviewed like any other code. Not every create verb is idempotent:
`createContainer` and `createNetwork` fail (409) when the name is taken,
while `createVolume` returns an existing volume of the same driver unchanged,
and `pull`, `tagImage` and `build` can be run again. A re-runnable script
lists what exists first (`containers`, `networks`, `volumes`, `images`, with
label filters) or inspects by name; `startContainer` reports a container
that already runs. There is no plan or diff step, no Compose file support,
and the deck does not detect drift.

- [Connecting](connecting.md): addresses, the API version, proxies, TLS,
  deadlines and caps.
- [Containers](containers.md): specs, the lifecycle, logs, stats, exec.
- [Images](images.md): pull, tag, build, remove, list.
- [Networks and volumes](networks-volumes.md).
- [System](system.md): ping, version, info, prune.
- [Cheatsheet](cheatsheet.md): every export.

## Conventions

Snippets assume this import:

```jennifer
import "@deckyard/docker/" as docker;
```

A first program: the client, the API version, one container from start to
end.

```jennifer
def c as docker.Client init docker.negotiate(docker.client("tcp://127.0.0.1:2375"));
def spec as docker.ContainerSpec init docker.containerSpec("alpine:3.22");
$spec = docker.withCmd($spec, ["echo", "hello"]);
def id as string init docker.createContainer($c, "", $spec);
docker.startContainer($c, $id);
def code as int init docker.waitContainer($c, $id, "not-running");
io.printf("%s(exit %d)\n", docker.logs($c, $id, []).stdout, $code);
docker.removeContainer($c, $id, false, false);
```

## Guides

| Page | What it covers |
|---|---|
| [Addresses](addresses.md) | the daemon's address as `DOCKER_HOST` writes it: unix sockets, TCP, TLS |
| [Connecting](connecting.md) | on this machine or elsewhere, the API version, deadlines and caps |
| [Containers](containers.md) | specs, the lifecycle, inspection, logs, stats and exec |
| [Images](images.md) | pull, tag, remove, build, list and inspect |
| [Networks and volumes](networks-volumes.md) | networks and volumes |
| [System](system.md) | ping, version, info and prune |
| [Errors](errors.md) | `DockerError`, and the references checked before a request is sent |
| [What the deck does not stream](streaming.md) | live logs, events and stats, and attached exec |

## Trademarks

Docker™ is a trademark of Docker, Inc. Other product and company names, such
as Podman™, may be trademarks of their respective owners. They are used only
to identify the products this deck works with. This deck is an independent
project, not affiliated with, sponsored or endorsed by Docker, Inc. or the
Podman project.
