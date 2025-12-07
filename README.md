# OS-ProcFS

A ProcFS (Process File System) implementation for the xv6 operating system.

## Overview

This project implements a `/proc` filesystem for xv6, providing a file-based interface to access process and system information. ProcFS exposes kernel data structures through virtual files, allowing user-space programs to query system state.

## Features

- Virtual filesystem mounted at `/proc`
- Process information access through file interface
- System-level statistics and metrics
- Read-only access to kernel data structures

## Project Contents

- `ProcFS.pdf` - Complete project documentation
- `xv6-public.zip` - Modified xv6 source code with ProcFS implementation

## Building

Extract the xv6 source and follow standard xv6 build procedures:

```bash
unzip xv6-public.zip
cd xv6-public
make
```

## Running

```bash
make qemu
```

## Documentation

See `ProcFS.pdf` for detailed implementation information and usage examples.
