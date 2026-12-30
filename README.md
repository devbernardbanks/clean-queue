# clean-queue

Small queue toolkit for daily scripts.

## Why

Built while working on a few side projects; sharing in case it is useful to someone else.

## Features

- Works well with pipes
- Small API with a single entry point
- Recursive mode available with a flag
- Configurable via environment variables or flags

## Getting started

```bash
cargo install neat-trace-kit
```

## Usage

```rust
const NeatTraceKit = require('neat-trace-kit');

NeatTraceKit.process('file.txt');
```

## Roadmap

- Add more examples to the README
- Consider a config file option
- Speed up the hot path a little

## License

MIT
