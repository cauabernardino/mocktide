# mocktide 🌊
A configurable mock server for testing network clients.

> [!IMPORTANT]
> **This repository is archived.** mocktide continues as
> [sparring](https://github.com/cauabernardino/sparring): the same engine, with a
> new scenario format, one port per scenario, readable failure diffs, JUnit
> output, a Python package (sync and async) and FIX support on the way.
> Scenarios move over with small changes: see sparring's `examples/`.

Main workflow:
- Create a mapping file (example in [Mapping File](#mapping-file))
- Start the server pointing to your mapping file
  - You can optionally set different host, port and report file path
- Run your client binding to server port
  - Server will validate expected received messages
- Check server logs and result file
  - Result file is in JUnit XML format, written once the server stops
    (`Shutdown` action, Ctrl-C or SIGTERM)
    - Each connection is a test suite named after the mapping; with several
      connections they are numbered, e.g. `My test (connection 2)`
    - Each `Recv` action is a test case


## How to run 
_For now, still not released_

Simplest usage example, of a SBE logon req/ack:
```bash
# For checking options
$ cargo run -- --help

# Run the server
$ cargo run -- -v  examples/sbe.yaml 

# Optionally, Run the server, setting the output file in a different path
$ cargo run -- -v -r path/to/test.xml examples/sbe.yaml 

# In another terminal
$ python3 examples/client_sbe.py
```

Several clients against one server, collected in a single report with one test
suite per connection:
```bash
$ cargo run -- examples/multi.yaml

# In another terminal: 3 clients, or 5 where client 2 sends a wrong message
$ python3 examples/client_multi.py
$ python3 examples/client_multi.py -n 5 --wrong 2
```

## Mapping file
Mapping file basic structure
```yaml
# Name for the test
name: My test

# Mapping of messages to be handled by the server, either to be sent or received
# name: value (text or binary repr)
# Each character is one byte: "\xNN" is the byte NN, so "\x80" is 0x80, not its
# UTF-8 encoding. Characters above "\xFF" are rejected.
messages:
  first_msg: "\x01\x02\x03\x04"
  second_msg: "\x04\x03\x02\x01"
  third_msg: "\x01\x00\x00\x01"

# Sequence of server actions (Send, Recv, Shutdown) to be executed
actions:
  - execute: Recv
    message: first_msg
  - execute: Send
    message: second_msg
    wait_for: 2  # You can set a waiting time for an action, in seconds
  - execute: Recv
    message: third_msg
    timeout: 5  # How long a Recv waits for its message, in seconds (default: 30)
  - execute: Recv
    message: third_msg
  - execute: Shutdown
```

Actions:
  - Send => server will send the mapped message
  - Recv => server will wait for the mapped message and validate it
  - Shutdown => server will shutdown, will not require a mapped message

Actions stop at the first failure (mismatch, timeout or closed connection). Any
remaining `Recv` is reported as skipped, and a remaining `Shutdown` still stops the
server, so a failed run never leaves it hanging.

## Roadmap

- [x]  TCP server
- [x]  CLI
- [x]  Tests (First test setup and CI)
- [x]  Sleep/wait logic
- [x]  Results output
- [ ]  Tests and documentation for outputs
- [ ]  UDP server
- [ ]  Better examples
