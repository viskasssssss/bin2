
<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/resources/branding/bin2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="/resources/branding/bin2-light.svg" />
    <img alt="bin2 logo" src="/resources/branding/bin2-light.svg" height="300" width="200" />
  </picture>
</h1>

<h4 align="center">Library designed to make binary data serialization and deserialization straightforward</h4>

<p align="center">
    <a href="https://opensource.org/licenses">
        <img src="https://img.shields.io/crates/l/bin2"
            alt="License: MIT OR Apache 2.0">
    </a>
    <a href="https://crates.io/crates/bin2">
        <img src="https://img.shields.io/crates/v/bin2"
            alt="Crates.io">
    </a>
</p>


<p align="center">
  <a href="#quick-usage">Quick Usage</a> •
  <a href="#installation">Installation</a> •
  <a href="#examples">Examples</a> •
  <a href="#license">License</a>
</p>

## Quick Usage

```rust
fn main() -> std::io::Result<()> {
    // Serialize a string
    let mut writer = bin2::Writer::new();
    writer.write(&"Hello, bin2!".to_string())?;

    // Write binary data to a file
    let mut output = std::fs::File::create("hello.bin")?;
    writer.write_to(&mut output)?;

    // Read the binary file
    let bytes = std::fs::read("hello.bin")?;
    let mut reader = bin2::Reader::from_bytes(&bytes);

    // Deserialize the string
    println!("{}", reader.read::<String>()?);

    Ok(())
}
```

```text
> Hello, bin2!
```

## Installation

Add **bin2** to the dependencies in your *Cargo.toml* file:

```toml
[dependencies]
bin2 = "0.2"
```

or run

```bash
cargo add bin2
```

## Examples

More examples are available in the [`examples/`](./examples/) directory:

- [`hello-bin2.rs`](./examples/hello-bin2.rs) — basic serialization and deserialization.
- [`bin-repr.rs`](./examples/bin-repr.rs) — custom binary representations using `BinRepr`.

### License

<sup>
Licensed under either of <a href="LICENSE-APACHE">Apache License, Version
2.0</a> or <a href="LICENSE-MIT">MIT license</a> at your option.
</sup>

<br>

<sub>
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in bin2 by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.
</sub>

---

<p align="center">
    <a href="https://boosty.to/viskas.dev/donate">
        <img src="https://img.shields.io/badge/Boosty-viskas.dev-F15F2C?style=social&logo=ko-fi"
            alt="License: MIT OR Apache 2.0">
    </a>
    <a href="https://www.youtube.com/@visk4s">
        <img src="https://img.shields.io/badge/YouTube-@visk4s-FF0000?style=social&logo=youtube"
            alt="License: MIT OR Apache 2.0">
    </a>
</p>
