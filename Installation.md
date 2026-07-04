## Homebrew (Recommended)

hideDot can be installed using Homebrew:

```bash
brew tap youhide/homebrew-youhide
brew install hidedot
```

> **Untrusted tap?** Recent Homebrew versions require you to trust third-party
> taps before the first install. If you see
> `Refusing to load formula ... from untrusted tap`, approve the tap once with:
>
> ```bash
> brew trust youhide/youhide
> ```
>
> Then re-run `brew install hidedot`. This is a one-time step per machine.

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
