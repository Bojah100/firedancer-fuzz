# firedancer-fuzz

Coverage-guided libfuzzer campaign against the Firedancer GUI HTTP server
(`fd_http_server.c` + WebSocket frame parser).

Builds with clang + ASAN + UBSAN, runs `fuzz_httpserver` (the harness
shipped in `firedancer/src/waltz/http/fuzz_httpserver.c`) with a
boundary-stressed seed corpus.

## Usage

Manual run:
- Workflow dispatch from the Actions tab. Inputs:
  - `duration_minutes` per worker (default 60)
  - `workers` (default 4 = 4 parallel matrix jobs)

Scheduled: daily at 04:00 UTC.

Crashes are uploaded as artifacts named `crashes-worker<N>`. Logs as
`log-worker<N>`.

## Seed corpus

Boundary inputs covering CL parsing, WS upgrade, WS frame edge cases.
See `corpus/`.
