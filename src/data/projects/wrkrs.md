---
featured: false
title: "wrkrs"
description: "A modern HTTP benchmarking tool, a Rust port of wrk that generates significant load from a single multi-core CPU, with pluggable Lua, JavaScript, and config-file scripting engines."
projectType: published
year: 2026
status: "ongoing"
version: "1.1.0"
mainTags: ["rust", "http", "cli"]
links:
  [
    { title: "View on GitHub", url: "https://github.com/emrecancorapci/wrkrs", primary: true },
    { title: "View on crates.io", url: "https://crates.io/crates/wrkrs" },
  ]
blocks:
  [
    {
      title: "Key Capabilities",
      type: "list",
      onTop: true,
      content:
        [
          "Drop-in replacement for wrk with a byte-compatible command line and report (`-o legacy`)",
          "Multithreaded load generation with scalable event notification (epoll, kqueue)",
          "Built-in pluggable scripting engines (LuaJIT, Lua 5.4, QuickJS for JavaScript)",
          "TOML or JSON benchmark files for request shaping and stop conditions without code",
          "Templating tags ({{n}}, {{rand}}) and [capture] rules in benchmark files",
          "Modern, legacy, JSON, and HTML report formats, the JSON one carrying a versioned schema",
          "An engine contract backed by a conformance suite, so new languages plug in additively",
        ],
    },
    {
      title: "Stack",
      type: "records",
      onTop: false,
      content:
        [
          ["Event loop", "mio (epoll, kqueue)"],
          ["HTTP parsing", "httparse"],
          ["TLS", "rustls"],
          ["Lua engine", "mlua (vendored LuaJIT 2.1 / Lua 5.4)"],
          ["JavaScript engine", "rquickjs (QuickJS)"],
          ["Workspace", "wrkrs + wrkrs-engine + wrkrs-engine-tests"],
        ],
    },
    {
      title: "Tags",
      type: "tags",
      onTop: false,
      content:
        [
          "rust",
          "http",
          "benchmarking",
          "load-testing",
          "cli",
          "system-programming",
          "lua",
          "javascript",
          "event-driven",
        ],
    },
  ]
---

wrk asks little of you. Give it one multi-core machine, a dozen threads, and it returns hundreds of thousands of requests per second. Under the hood it is a small thread pool where each thread runs its own event loop over epoll or kqueue, and that design is what pulled me in. wrkrs began as a Rust port of it. The git history carries the original C implementation up to the 1.0 release that removed it, and I spent months chasing one question: **how faithful can a port be?**

The ground rule never changed. wrkrs is a drop-in replacement. The command line stays byte compatible with wrk, and `-o legacy` reproduces the original report byte for byte, so existing docs, CI jobs, and muscle memory keep working. The numbers are the easy part. You also match the layout, the spacing, the rounding, and the order every statistic prints in. If your output differs by one space, the port is wrong.

    wrkrs -t12 -c400 -d30s http://127.0.0.1:8080/index.html

```
Running 30s test @ http://127.0.0.1:8080/index.html
  12 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   635.91us    0.89ms  12.92ms   93.69%
    Req/Sec    56.20k     8.07k   62.00k    86.54%
  22464657 requests in 30.00s, 17.76GB read
Requests/sec: 748868.53
Transfer/sec:    606.33MB
```

Each thread runs a mio event loop and holds its share of the connections. `httparse` handles the wire format, and `rustls` carries the TLS runs. I ported the histogram math to behave like the original, so the percentile rows stay trustworthy.

wrkrs keeps the classic wrk Lua API verbatim. The Lua engine embeds the default environment from the original `wrk.lua`, and I kept the quirks on purpose. Script arguments arrive at `args[0]`, header order in generated requests follows Lua table hashing like wrk, and when a script fails to load, wrkrs prints the error and the run continues with the default request. Compatibility here means behaving the same, quirks included.

```lua
counter = 0

request = function()
   path = "/" .. counter
   wrk.headers["X-Counter"] = counter
   counter = counter + 1
   return wrk.format(nil, path)
end
```

The port went further than Lua, and this is the part I am proudest of. I turned the scripting layer into a contract. The `wrkrs-engine` crate defines the `ScriptEngine` trait plus the host services an engine consumes (the thread object, the stats views handed to `done`, the restricted `Value` copy type, the declared capabilities). LuaJIT (vendored), Lua 5.4, and QuickJS ship as compile-time features, and `-E` lists what the binary carries. The conformance suite in `wrkrs-engine-tests` drives every engine through the same checks (request bytes, callback wiring, value transfer rules, capability honesty). A green run is the compatibility bar, so adding another language later stays additive.

Some benchmarks need no code. The config engine takes a TOML or JSON file instead.

```toml
[request]
method = "POST"
path = "/api"

[request.headers]
Content-Type = "application/x-www-form-urlencoded"

[stop]
requests = 1000
```

Templating tags (`{{n}}`, `{{rand}}`) build per-request paths and bodies, a `[capture]` rule copies a response header (a session cookie, say) onto later requests, and `[stop]` conditions end the run after a request or byte budget. The parser treats the file as data and stays strict about it. Unknown fields fail the run instead of falling back to defaults.

Reports come in four shapes. Modern is a clean layout with the percentile rows always present, legacy stays byte compatible with wrk, JSON is one machine-readable object, and HTML is a self-contained page with the latency distribution charted. The JSON report carries a `schema` version under an additive-only policy. I add fields, and I never rename, retype, or remove them. A CI consumer parses reports without chasing releases. `-O` writes the report to a file and keeps stdout clean.

The strangest part of porting was inheriting decisions. I had to understand why each one worked instead of making my own. I came out with a working knowledge of event loops and histogram math, and opinions about scripting costs. LuaJIT callbacks run in well under a microsecond, QuickJS pays several times that per request. The 2.0 line takes wrkrs past wrk. Next up are a constant-rate mode, load-generator self-diagnostics, regression comparison with thresholds, and HTTP/2 once the line settles. The crate is on crates.io, and `cargo install wrkrs` gets you the binary.
