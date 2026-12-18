# nano-log-tailer

> Lightweight Python CLI utility (2e0cf4) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/kylie33/nano-log-tailer.git
cd nano-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "nord, cobalt, echo"
log-tailer --verbose
```

## Highlights

- Build `0.8.3` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 kylie33.
