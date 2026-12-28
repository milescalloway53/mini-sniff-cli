# mini-sniff-cli

A simple pipeline for log processing.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- Handles spaces in file names
- Supports reading from stdin
- Exit codes that make sense in CI
- Sensible defaults, everything configurable

## Getting started

```bash
npm install mini-sniff-cli
```

## Usage

```javascript
$ mini-sniff-cli check ./config
$ mini-sniff-cli check ./config --strict
```

## Roadmap

- Publish prebuilt binaries
- Add a Windows-specific test matrix
- Speed up the hot path a little
- Improve error messages for common mistakes

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
