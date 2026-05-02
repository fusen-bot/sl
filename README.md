# SL — Steam Locomotive

> A terminal locomotive that punishes your mistyped `ls` with ASCII art glory.

```
      ====        ________                ___________
  _D _|  |_______/        \__I_I_____===__|_________|
   |(_)---  |   H___________|            |  |  =|
   /     |  |   H  ---------  |  ____    |  |  =|
  |      |  |   H  | []  [] |  |  __|   |  |  =|
  | ________|___H__|________|__|_|____|__|_|__=|____
  |/ |-------------------------------|____________/
```

## What Is This?

`sl` (Steam Locomotive) is a classic Unix joke program originally written by **Toyoda Masashi** in 1992. When you accidentally type `sl` instead of `ls`, a fully animated ASCII steam locomotive chugs across your terminal — complete with smoke, wheels, and optional disasters.

This repository preserves the original C source code with all its legendary features intact.

## Features

| Flag | Effect |
|------|--------|
| `-l` | A longer locomotive |
| `-F` | The locomotive flies away |
| `-c` | C51 locomotive (alternative design) |
| `-a` | An accident occurs — people falling off the train |

## Build & Install

```bash
# Build
make

# Run (from source)
./sl

# System-wide install
sudo make install
```

### macOS (Homebrew)

```bash
brew install sl
```

## Usage

```bash
sl          # Steam locomotive crosses your terminal
sl -l       # Longer train
sl -F       # It flies
sl -c       # C51 variant
sl -a       # Accident mode
```

### Recommended Alias

Add to your shell config (`.zshrc` / `.bashrc`) for maximum punishment:

```bash
alias ls='ls --color=auto'  # This should prevent most typos... mostly.
```

## Origins

This project is the original work of **Toyoda Masashi** (`mtoyoda@acm.org`), first released in 1992. It has become one of the most iconic Unix programs in computing history — a testament to the creativity and humor of early hacker culture.

The code is provided under Toyoda Masashi's permissive license: *"Everyone is permitted to do anything on this program including copying, modifying, and improving, unless you try to pretend that you wrote it."*

## License

Copyright 1993, 1998, 2014 Toyoda Masashi. See [LICENSE](LICENSE) for details.
