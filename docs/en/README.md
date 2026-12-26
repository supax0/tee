<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# tee

**Copy what is read or written to a second place**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A writer that writes to two places, and a reader that copies what it reads.

## Features

- A writer that gives every byte to two writers
- A reader that writes what it reads to a writer
- Both give back what they were made of

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add tee
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `tee` | `تفريع` | The writer and the reader |

## Notes

- They work with any reader and writer: files, sockets and buffers.

## License

[MIT](../../LICENSE)
