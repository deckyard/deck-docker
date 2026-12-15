<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Errors

Every failure of kind `"docker"` is a `docker.DockerError`: a request the
daemon refused (`status` is its HTTP status, `detail` Docker's own
`message`), an error the daemon reported inside a 2xx answer (a pull or
build that failed part way, a wait that ended in an error: `status` 200),
or an error the deck raised itself (`status` 0). Status 0 covers an
argument or address refused before sending, an API version `negotiate`
cannot use, a 2xx answer the deck cannot use (not JSON, no id, a broken
log frame), a build context it cannot pack, and an `http` failure of a
kind other than the generic ones; it never means the daemon was
unreachable, and most of it is final whatever you repeat. The generic
kinds pass through: a response over a cap (or a JSON answer
nested past the decoder's caps) is `"limit"`, a deadline that passed
`"timeout"`, a connection closed mid-answer `"closed"`, a cancelled task
`"cancelled"`, and a daemon the deck cannot reach (refused, reset,
unreachable, a name that does not resolve, a failed TLS handshake) is
`"net"`: the `net.NetError` that `http` threw, with `op`, `reason`, `sent`
and `replied` to read once the kind matches. Match the kind and the status,
never the message:

```jennifer
try {
    docker.startContainer($c, "web");
} catch (err) {
    if ($err.kind == "docker" and $err.status == 404) {
        io.printf("no container named web\n");
    } else {
        throw $err;
    }
}
```

A helper that takes a caught error is typed `docker.DockerError`, not
`Error`.

## Checked before sending

Container, network and volume references, image references
(`[registry[:port]/]path[:tag][@digest]`, lower-case path), tags, label
keys and values, environment variable names, ports and host addresses,
signals, filters and query parameter names are checked before they go
into a URL or a body; a bad one throws a `DockerError` with `status` 0
and nothing is sent. The checks refuse only what the daemon or the kernel
would: a label key is any text without control characters and a value may
span lines; an environment variable name is anything without `=` (so
`my.var` works); neither holds a NUL. A numeric signal is 1 to 64.
