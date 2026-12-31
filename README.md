# Hi, I’m Gokul

I’m a software engineer interested in how ML platforms work at scale. I like figuring out why systems slow down, how they recover from failures, and what makes them easier for developers to use.

## [Tailpair](https://github.com/GokulRaj2210/tailpair) · Inference latency

Two builds meet a 100 ms deadline on three of six requests each. Were they the same three?

Run the synthetic example from the Tailpair directory with Python 3.10+.

```sh
python3 tailpair.py demo/baseline.csv demo/candidate.csv --deadline-ms 100
```

Matching by request ID reveals two new misses and two recoveries. One request slips from 100 to 101 ms. Another fails in just 4 ms. The demo exits with code 1 to flag the new misses.

## [Cartograph](https://github.com/GokulRaj2210/cartograph-mcp) · Code navigation

Before changing a function, I want to know who calls it and which tests to run first. Cartograph follows callers and imports in a local SQLite graph. Its CLI and MCP server suggest tests, but dynamic calls can escape static analysis.

[Explore Cartograph’s own code graph](https://gokulraj2210.github.io/cartograph-mcp/)

## More projects

| Project | What it helps you do |
| --- | --- |
| [MCP Callcheck](https://github.com/GokulRaj2210/mcp-callcheck) | Replay saved inputs against changed tool schemas without calling a server. |
| [Stencil Decode](https://github.com/GokulRaj2210/stencil-decode) | See why a token was blocked during constrained decoding. |
| [Rerun Receipt](https://github.com/GokulRaj2210/rerun-receipt) | Separate time spent repeating successful CI jobs from time spent recovering failures. |
| [Batch Window](https://github.com/GokulRaj2210/batch-window) | Simulate when padding makes a larger inference batch slower. |
| [Agent Flight Recorder](https://github.com/GokulRaj2210/agent-flight-recorder) | Replay recorded model calls in regression tests. |
