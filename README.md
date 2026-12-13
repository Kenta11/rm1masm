# MICRO-1 micro assembler written in Rust

[![Tests](https://github.com/Kenta11/rm1masm/actions/workflows/main.yml/badge.svg)](https://github.com/Kenta11/rm1masm/actions/workflows/main.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

`rm1masm` is the micro assembler for MICRO-1, a tiny microprogram-controlled computer for educational purposes.

## Command-line options

```
$ rm1masm --help
rm1masm 1.0.4
MICRO-1 micro assembler written in Rust

USAGE:
    rm1masm [OPTIONS] <input>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -o, --output <output>    Sets output path

ARGS:
    <input>    source code
```

## Installation

```
cargo install rm1masm
```

If you want prebuilt binaries, see the [releases page](https://github.com/Kenta11/rm1masm/releases).

## Reference

- 馬場敬信：マイクロプログラミング，昭晃堂（1985）

## Link

- simulator: [m1sim](https://github.com/kaien3/micro1)
- assembler: [rm1asm](https://github.com/Kenta11/rm1asm)
- cpu: [micro-alpha](https://github.com/Kenta11/micro-alpha)

## License

`rm1masm` is licensed under MIT license. See [LICENSE](LICENSE) for details.
