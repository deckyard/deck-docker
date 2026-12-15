<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# What the deck does not stream

The bundled `http` module reads a whole response before it returns, so
the deck uses the one-shot forms only: `logs` reads what is there (no
`follow`), `stats` takes one sample, and `pull` and `build` read their
JSON-lines progress once the work is done and report how it ended. Live
streams (`logs?follow`, `events`, `stats?stream`) need `http.openStream`
(0.29.0), which the deck does not use yet. Exec output needs the hijacked connection of
`exec/start`, so `exec` runs detached and `waitExec` reports the exit
code; `attach` waits for the same. Compose is client-side, not part of the
Engine API.
