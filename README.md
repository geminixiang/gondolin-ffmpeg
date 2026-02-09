# Gondolin FFmpeg Environment

This project creates a custom [Gondolin](https://github.com/earendil-works/gondolin) micro-VM environment pre-configured with **FFmpeg**, Node.js, and Python. It provides a secure, isolated sandbox for media processing tasks on macOS (Apple Silicon) and Linux.

## Features

- **Base System**: Minimal Alpine Linux (Virt kernel).
- **Architecture**: `aarch64` (optimized for Apple Silicon).
- **Pre-installed Tools**:
  - `ffmpeg` (Media processing)

## Quick Start

```shell
GONDOLIN_GUEST_DIR=./assets gondolin bash
```

## Prerequisites

https://github.com/earendil-works/gondolin
