
# ricat Wiki

Welcome to the wiki for `ricat`, a Rust-based implementation of the classic Unix `cat` command. This project reimagines `cat` with modern Rust programming techniques, focusing on extensibility, performance, and ease of use.

## Overview

`ricat` stands for Rust-Implemented `cat`, drawing inspiration from GNU Core Utilities' `cat` command. It demonstrates Rust's capabilities in system utilities development, offering a modular and trait-based design for extending functionality.

## Getting Started

### Installation

To install `ricat`, ensure you have Rust and Cargo installed on your system. If Rust is not installed, you can get it from [the official Rust website](https://www.rust-lang.org/tools/install).

Install `ricat` from crates.io using Cargo:

```bash
cargo install ricat
```

This command makes the `ricat` binary available in your terminal.

## Features and Example Commands

`ricat` introduces a range of features, each designed to enhance your command-line experience. Below are the features along with example commands:

### Read a File

```bash
ricat my_file.txt
```

Reads and displays the content of `my_file.txt`.

### Enable Line Numbering

```bash
ricat -n my_file.txt
```

Displays the content of `my_file.txt` with line numbers.

### Append `$` at the End of Each Line

```bash
ricat -d my_file.txt
```

Appends a `$` sign at the end of each line in `my_file.txt`.

### Concatenate Multiple Files

```bash
ricat file1.txt file2.txt file3.txt
```

Concatenates and displays the contents of `file1.txt`, `file2.txt`, and `file3.txt`.

### Search Within a File

```bash
ricat --search --text "pattern" my_file.txt
```

Searches for "pattern" in `my_file.txt` and displays lines containing the pattern.

### Read from stdin

```bash
ricat
```

Displays "Hello, ricat" by reading from standard input (stdin).

### Apply Pagination

```bash
ricat --pages my_large_file.txt
```

Displays the content of `my_large_file.txt` with pagination according to the terminal window size.

### Piping output to ricat

```bash
df | ricat --search --text "nvme0"
```
`df` shows the disk usage of all the disks in the system, by piping that output to ricat, we can see the disk usage by all the paritions of the disk denoted by : nvme0.


## Extending `ricat`

To add new features to `ricat`, implement the `LineTextFeature` trait for your struct. This approach makes it straightforward to integrate new functionalities.

## How to Contribute

Contributions are welcome! If you have ideas for new features or improvements, please submit a pull request or open an issue on our GitHub repository.
