## Homebrew (Recommended)

hideDot can be installed using Homebrew:

```bash
brew tap youhide/homebrew-youhide
brew install hidedot
```

## From Source

You can also build from source:

```bash
git clone https://github.com/youhide/hideDot.git
cd hideDot
go build -o hidedot ./src/main.go
```

## Verify Installation

```bash
# Check version
hidedot --version

# Show help
hidedot --help
```

## Requirements

- Go 1.21+ (for building from source)
- macOS, Linux, or Windows
