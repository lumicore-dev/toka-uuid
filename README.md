# toka-uuid

High-performance, compile-stable UUID library for the **Toka** programming language.

Supports standard **UUID v4 (Random-based)** and modern **UUID v7 (Time-ordered, B-Tree friendly)**.

## Features

- **UUID v4**: Cryptographically-ish secure pseudo-random UUID generation.
- **UUID v7**: Strict monotonicity within identical milliseconds to eliminate database B-Tree index splits.
- **Zero-Heap Allocation Formatting**: Formats the UUID directly into a stack-allocated buffer via `write_hex`.
- **Pure Toka**: Relies only on pure CPU-bound mathematical bitwise operations.

## Installation

Add the package dependency in your `package.tk`:

```toka
pub const PACKAGE = (
    name = "my_project",
    version = "0.1.0",
    dependencies = (
        toka_uuid = "0.1.1"
    )
)
```

## Quick Start

### Basic Generation

```toka
import toka_uuid::*
import std/io::println

fn main() -> i32 {
    // Generate UUID v4
    auto id_v4 = new_v4()
    println("UUID v4: {}", id_v4.to_string())

    // Generate UUID v7 (Time-ordered)
    auto id_v7 = new_v7()
    println("UUID v7: {}", id_v7.to_string())

    return 0
}
```

### High-Throughput Generator (Monotonic UUID v7)

To guarantee strict monotonicity and minimize B-Tree index page splits, maintain a stateful `Generator#`:

```toka
import toka_uuid::*
import std/io::println

fn main() -> i32 {
    auto g# = Generator::new()

    auto id1 = g#.next_v7()
    auto id2 = g#.next_v7()
    
    println("id1: {}", id1.to_string())
    println("id2: {}", id2.to_string())
    return 0
}
```

### Zero-Allocation Hex Formatting

Avoid heap allocations entirely by formatting the UUID directly into a stack-allocated buffer of 36 characters:

```toka
import toka_uuid::*
import std/io::println

fn main() -> i32 {
    auto id = new_v4()
    auto buf# = ['\0'; 36]
    id.write_hex(buf)

    // buf now contains the 36-char formatted UUID
    return 0
}
```

## Compilation

Compile your project specifying the path to `toka_uuid`:

```bash
tokac src/main.tk -I path/to/toka-uuid/lib -P toka_uuid=path/to/toka-uuid/lib/toka_uuid/mod.tk -o my_app
```

## License

This library is licensed under the Apache License 2.0 or the MIT License.
