
# ricat Wiki

Welcome to the official wiki page for `ricat`, a robust tool designed to enhance your command-line efficiency with Rust's power. This documentation aims to provide comprehensive insights into installing, using, and contributing to `ricat`.

## Quick Links
- [Getting Started](#getting-started)
- [Using ricat](#using-ricat)
- [Extensibility](#extensibility)
- [Contributing to ricat](#contributing-to-ricat)
- [Troubleshooting](#troubleshooting)

## Getting Started

### Prerequisites
Before you begin, ensure Rust and Cargo are installed on your system. Visit the [official Rust installation guide](https://www.rust-lang.org/tools/install) if you haven't installed Rust yet.

### Installing ricat
To install `ricat`, use the following Cargo command:
```bash
cargo install ricat
```
This will download and install the latest `ricat` version from crates.io. Crates.io link : [ricat](https://crates.io/crates/ricat)

## Using ricat

`ricat` can perform a variety of tasks from displaying file contents to concatenating files, and even encoding or decoding base64 data. Here's how to use some of its features:

- **Displaying Files**
    Display the contents of a file simply:
    ```bash
    ricat file.txt
    ```

- **Line Numbering**
    To view a file with line numbers:
    ```bash
    ricat -n file.txt
    ```

- **Appending Symbols**
    Append a dollar sign at the end of each line:
    ```bash
    ricat -d file.txt
    ```

- **Concatenating Files**
    Combine multiple files:
    ```bash
    ricat file1.txt file2.txt file3.txt
    ```

- **Searching in Files**
    Search for text within a file:
    ```bash
    ricat --search --text "search_query_or_regex" file.txt
    ```

- **Encoding/Decoding Base64**
    Encode or decode base64 data:
    ```bash
    ricat --encode-base64 message.txt
    ricat --decode-base64 encoded.txt
    ```

## Extensibility

Adding new features to `ricat` is designed to be straightforward. Implement the `LineTextFeature` trait for your struct, and you can easily extend `ricat`'s functionality to include your custom feature.

## Contributing to ricat

Any Contributions are welcome! Whether you're fixing bugs, adding new features, or improving documentation, your help makes `ricat` better for everyone. To contribute, submit a pull request or open an issue on our GitHub repository.

## Troubleshooting

Encountered an issue? Check out the [GitHub Discussions](https://github.com/adityanav123/ricat/discussions) page to report bugs or find solutions.
