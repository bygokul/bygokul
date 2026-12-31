# Hi, I’m Gokul

I’m a software engineer interested in how ML platforms work at scale. I like figuring out why systems slow down, how they recover from failures, and what makes them easier for developers to use.

## [Cartograph](https://github.com/bygokul/cartograph-mcp) · Developer tools

Which tests should run first after you change a shared function? Cartograph follows callers and imports in a local SQLite graph. Its CLI and MCP server show which files depend on a change and suggest tests to run. Dynamic calls can escape static analysis, so I keep the full CI suite.

**[Explore the live demo](https://bygokul.github.io/cartograph-mcp/)** to see what depends on Cartograph’s own graph store.

## [Batch Window](https://github.com/bygokul/batch-window) · Inference infrastructure

When does a larger batch make inference slower? On a synthetic trace of 80 requests, a batch cap of 2 produced **40.9 ms p95 latency** versus **142.9 ms** at a cap of 8. Long requests forced their shorter neighbors to use more padding.

This simulation uses a simple cost model with zero wait time. It measures no GPU hardware. Reproduce it from the Batch Window directory with Python 3.10+.

```sh
python3 batch_window.py examples/mixed.csv --size 8,2 --wait 0 --budget 100
```

## More projects

| Project | What it helps you do |
| --- | --- |
| [MCP Callcheck](https://github.com/bygokul/mcp-callcheck) | Replay saved inputs against changed tool schemas without calling a server. |
| [Stencil Decode](https://github.com/bygokul/stencil-decode) | See why a token was blocked during constrained decoding. |
| [Rerun Receipt](https://github.com/bygokul/rerun-receipt) | Separate time spent repeating successful CI jobs from time spent recovering failures. |
| [Tailpair](https://github.com/bygokul/tailpair) | Compare the same inference requests across builds to find deadline misses hidden by equal totals. |
| [Agent Flight Recorder](https://github.com/bygokul/agent-flight-recorder) | Replay recorded model calls in regression tests. |
