# Hello World Rust 🦀

My first program written in [Rust](https://www.rust-lang.org/), following the official [Rust installation guide](https://www.rust-lang.org/learn/get-started). This project uses the `ferris_says` crate to print a friendly greeting from Ferris the crab.

## Description

This is a simple introductory Rust program that demonstrates:

- Setting up a Rust project with Cargo
- Adding and using an external crate (`ferris_says`)
- Basic standard library usage (`std::io`)
- Printing formatted output to the terminal

## Code

```rust
use ferris_says::say;
use std::io::{BufWriter, stdout};

fn main() {
    let stdout = stdout();
    let message = String::from("Hello fellow Rustaceans!");
    let width = message.chars().count();
    let mut writer = BufWriter::new(stdout.lock());
    say(&message, width, &mut writer).unwrap();
}
```

## Prerequisites

- [Rust and Cargo](https://www.rust-lang.org/tools/install) installed on your machine

## Getting Started

### Clone the repository

```bash
git clone https://github.com/nkonondememiguel3-droid/hello-world-rust.git
cd hello-world-rust
```

### Build and run

```bash
cargo run
```

### Expected output

```
 ____________________________
< Hello fellow Rustaceans! >
 ----------------------------
        \
         \
            _~^~^~_
        \) /  o o  \ (/
          '_   -   _'
          / '-----' \
```

## Dependencies

This project uses the following crate, declared in `Cargo.toml`:

```toml
[dependencies]
ferris_says = "0.3"
```

## Learning Resources

- [The Rust Programming Language Book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [ferris_says crate on crates.io](https://crates.io/crates/ferris_says)

## License

This project is open source and available for learning purposes.

## Author

Created as part of my journey learning Rust 🚀
