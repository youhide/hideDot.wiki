## Homebrew (Recommended)

hideDot can be installed using Homebrew:

```bash
brew tap youhide/homebrew-youhide
brew install --cask hidedot
```

> hideDot is distributed as a Homebrew **cask** (pre-compiled binary). Older
> releases used a formula — see [Upgrading](#upgrading-from-an-older-version)
> below if you installed before the switch.

## Upgrading from an older version

If you first installed hideDot when it was published as a Homebrew **formula**
(`brew install hidedot`), a normal `brew upgrade` may not switch you to the cask
automatically. If it doesn't, migrate manually:

```bash
brew uninstall hidedot
brew install --cask hidedot
```

## From Source

You can also build from source:

```bash
git clone https://github.com/youhide/hideDot.git
cd hideDot
go build -o hidedot ./src
```

## Verify Installation

```bash
# Check version
hidedot --version

# Show help
hidedot --help
```

## Requirements

- Go 1.23+ (for building from source)
- macOS, Linux, or Windows
