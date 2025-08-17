# Unix-Network-Roadmap — Detailed, Phase-by-Phase Requirements

Below is a **requirements-driven blueprint** you can implement incrementally. Each phase has: Goals, Deliverables, Interfaces/APIs, Constraints, Observability, Tests/Acceptance, and Stretch items. I’ve also specified **utility modules** (logging, fd helpers, timers, buffers, etc.) with concrete functions and behaviors.

---

# Phase 0 — Lab Toolkit & Project Skeleton

### Goals
- Establish a clean repo layout, repeatable build, editor/IDE fidelity, and basic tooling for debugging and benchmarking.

### Deliverables
- **Repo tree**
  ```
  mini-relay/
    build/               # artifacts (ignored by VCS)
    include/             # public headers for your modules
    src/
      common/
        log.c/.h
        fd.c/.h
        addr.c/.h
        buf.c/.h
        timewheel.c/.h    # optional (or timerheap.c/.h)
      client/
        tcpcat.c          # simple client tools
      server/
        echo.c            # Phase 1 server
      http/
        http_server.c     # Phase 3
        http_parser.c/.h  # lightweight state machine
      proxy/
        proxy.c           # Phase 4
    tests/
    scripts/
    Makefile
    .clang-format
    .clangd or compile_commands.json
  ```

- **Build & IDE**
  - Makefile builds all targets with warnings as errors for your code:  
    `CFLAGS += -Wall -Wextra -Wconversion -Wshadow -Wpointer-arith -Wcast-qual -Wmissing-prototypes -Wstrict-prototypes -Werror -g -O2 -D_GNU_SOURCE`
  - `clangd` configured via `compile_commands.json` (generate with Bear) **or** `.clangd` includes.
  - `clang-format` in root; run on save via Neovim.

- **Scripts**
  - `scripts/bench_http.sh`, `scripts/pcap.sh`, `scripts/trace.sh`, `scripts/buffersweep.sh` (stubs ok in Phase 0).

### Common Utility Modules (foundational)

**Logging (`log.h`)**
- `void log_init(int to_stderr, const char *file_path);`
- `void log_set_level(int level);` // levels: TRACE=0, DEBUG=1, INFO=2, WARN=3, ERROR=4
- `void log_set_timezone_local(int use_local);`
- `void log_fmt(int level, const char *fmt, ...);` // always includes: timestamp (RFC3339), pid, tid, level
- Must be **async-signal-safe** for `log_fmt_asyncsafe(int level, const char *msg)` used in rare signal paths.
- **Requirement:** single-line logs; no partial writes; flush on crash (atexit handler ok).

**FD helpers (`fd.h`)**
- `int fd_set_nonblock(int fd);` // must be idempotent; returns 0 or -1 with errno
- `int fd_set_cloexec(int fd);`
- `int fd_ignore_sigpipe(void);` // installs SIG_IGN or use `MSG_NOSIGNAL` default path on send
- `ssize_t fd_read(int fd, void *buf, size_t len);` // retry on EINTR, never loops on EAGAIN
- `ssize_t fd_write(int fd, const void *buf, size_t len);` // partial-write aware; returns bytes or -1
- `int fd_close(int fd);` // safe close; retries on EINTR
- **Requirement:** never block if fd is O_NONBLOCK; all functions document EAGAIN semantics.

**Address utils (`addr.h`)**
- `int addr_parse(const char *host_port, struct sockaddr_storage *ss, socklen_t *sl);` // supports IPv4/IPv6, `[::1]:8080`, `0.0.0.0:0`
- `const char *addr_str(const struct sockaddr *sa, char *buf, size_t buflen);` // prints `ip:port`
- `int tcp_listen(const char *host, const char *port, int backlog, int reuseport);`
- `int tcp_connect_start(const char *host, const char *port, int nonblock, int *out_fd);`

**Buffers (`buf.h`)**
- Ring buffer API:
  - `struct ringbuf *rb_new(size_t cap);`
  - `void rb_free(struct ringbuf *);`
  - `size_t rb_writable(const struct ringbuf *);`
  - `size_t rb_readable(const struct ringbuf *);`
  - `size_t rb_write(struct ringbuf *, const void *src, size_t n);` // returns bytes written
  - `size_t rb_read(struct ringbuf *, void *dst, size_t n);`       // returns bytes read
- **Requirement:** no realloc on hot path; capacity power-of-two for mask math; zero-copy `rb_peek_iov()` optional.

**Timers (`timerheap.h` or `timewheel.h`)**
- `typedef void (*timer_cb)(void *arg);`
- `timer_id tmr_add(uint64_t deadline_ms, timer_cb cb, void *arg);`
- `void tmr_cancel(timer_id id);`
- `void tmr_run(uint64_t now_ms);`
- **Requirement:** O(log N) or amortized O(1); monotonic clock only; unit tests for rollover and cancellation.

---

# Phase 1 — TCP Echo & Chat (Blocking → Non-blocking)
...

# Phase 2 — Event Loop & Scalability (poll → epoll/kqueue)
...

# Phase 3 — Minimal HTTP/1.1 Server (Keep-Alive, Static Files)
...

# Phase 4 — Reverse Proxy (Frontend ↔ Backend)
...

# Phase 5 — UDP & Multicast
...

# Phase 6 — TLS Termination
...

# Phase 7 — Advanced Linux Features (Pick 1–2)
...
