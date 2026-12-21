<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/resources/branding/bin2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="/resources/branding/bin2-light.svg" />
    <img alt="bin2 logo" src="/resources/branding/bin2-light.svg" height="300" width="200" />
  </picture>
</h1>

<h4 align="center">Library designed to make binary data serialization and deserialization straightforward</h4>

## Usage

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
